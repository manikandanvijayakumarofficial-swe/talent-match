# Interview preparation

These questions are about this repository. Figures that were not measured are not included.

## Two-minute explanation

TalentMatch is a Spring Boot API that stores a candidate, parses a PDF or DOCX resume with deterministic rules, and ranks jobs from a labeled sample catalog or from optional public Greenhouse, Lever, and Adzuna APIs. The ranker is a weighted sum over required skills, preferred skills, title synonyms, experience, location, and employment or salary. Every score includes the breakdown and the missing skills. Users can save, dismiss, and track applications. Feedback changes later scores by a fixed amount on the same title family. PostgreSQL is the source of truth. Redis caches job details, normalization, and recommendation pages. I would walk through deduplication next: same external id updates a row, same URL or the same company-title-location fingerprint does not create a second row.

## Five-minute explanation

Start from the request path. A JWT filter authenticates the caller. Candidate queries always start from that user id, so another person's resume id is a 404. Upload checks size, extension, MIME, and magic bytes, then stores a UUID filename. PDFBox or POI extracts text. The parser fills only fields it can see. Re-upload replaces extracted history and keeps manually entered skills. Preferences allow many locations and titles without a new resume.

Ingestion is a provider interface. The sample file is enabled by default and is marked synthetic. External providers stay off until credentials or board tokens exist. Timeouts and exponential retry wrap the HTTP calls. A full board snapshot expires jobs that disappeared. Adzuna is one search page, so it does not expire rows that were simply off the page.

Ranking loads active jobs, drops expired, excluded, and dismissed ones, and scores the rest. Weights sum to 1. Required and preferred skills are separate so a skill is not double-counted. Missing salary or missing years are neutral and named in the explanation. The result is stored in PostgreSQL and cached in Redis under a key that includes profile, preference, catalog, and feedback versions.

I would then mention the tests: parser, extractor, fingerprint, ranker, retry, and rate limit run without Docker. The end-to-end test uses Testcontainers. With Docker running it passed; without a daemon it is skipped.

## Architecture walkthrough

One process. Controllers, services, repositories. The ranker and parser are plain classes. Providers implement one interface. Flyway owns the schema. Hibernate validates it. Batch fetching and entity graphs avoid loading every skill row one by one, and `open-in-view` is false so a lazy load cannot escape the transaction. Async work uses a bounded pool, not a broker.

## Algorithm walkthrough

Compute six ratios. Multiply by 0.25, 0.15, 0.20, 0.15, 0.15, and 0.10. Add at most +8 or -16 from title-family feedback. Clamp to 0–100. Sort by score, required coverage, posted time, and id. Time is linear in jobs times skills and titles compared. The service keeps 50 rows.

## Questions

1. **Why is the ranker not a machine-learning model?** There is no labeled click or hire data. A weighted sum can be explained and tested with fixed inputs.

2. **Why split required and preferred skills?** One combined "skills" weight plus a required-coverage weight would count the same overlap twice.

3. **What happens when the job has no skills?** That component is 0.5 and the explanation says it is neutral. The job is not given a perfect or a zero score for missing text.

4. **What happens when the candidate has no skills?** Required coverage is 0 if the job lists requirements. The note says the profile is incomplete. The parser does not invent skills.

5. **How are title synonyms handled?** `TitleDictionary` maps aliases such as "Java developer" and "backend engineer" to one family. A seniority difference inside the family scores 0.72. Unknown titles use token Jaccard.

6. **How does feedback change ranking?** Dismiss hides the job. Relevant adds 4 points per mark on that canonical title, capped at 8. Not relevant subtracts 8, capped at 16. The text of the explanation includes the adjustment.

7. **How are ties broken?** Score, then required-skill coverage, then later posted time, then id.

8. **What is the complexity?** `O(J * (S + T))` time and `O(J)` space before the result limit.

9. **Why store recommendations in PostgreSQL if Redis exists?** Redis can be flushed. The table is the copy that survives. The cache key also changes when versions change.

10. **When is the recommendation cache stale?** It is addressed by profile version, preference version, catalog version, feedback count, and the weight values. A change produces a new key. TTL still bounds leftover keys.

11. **How do you dedupe jobs?** Same source and external id updates. Else same normalized URL. Else same hash of company, title, and location when all three are present. Different locations stay different jobs.

12. **Why not hash the description into the duplicate key?** Two different reqs at one company can share boilerplate. The fingerprint uses identity fields, not the whole description.

13. **Why does the sample file contain a duplicate URL?** So ingestion can show a duplicate count without a live API.

14. **Which providers can mark jobs expired?** Sample, Greenhouse, and Lever, because a successful call is treated as the full board. Adzuna returns one page, so missing ids are left alone.

15. **What stops the app from crawling a career site?** There is no HTML crawler. The HTTP client calls three documented JSON APIs and only when configured.

16. **How are timeouts and retries implemented?** `RestClient` uses a 3 second connect timeout and a 5 second read timeout. `RetryExecutor` retries the fetch with exponential backoff. The failure is stored on the ingestion run.

17. **Why is scheduled ingestion off by default?** A laptop should not call external APIs every six hours unless someone sets `INGESTION_SCHEDULED`.

18. **How does resume parsing avoid guessing?** Regex and section headers. No match means null. Skills must exist in the dictionary.

19. **How are malicious uploads limited?** Size, extension, MIME, magic bytes, page cap, paragraph cap, zip inflation ratio, encrypted PDF rejection, and a UUID storage name inside a root directory.

20. **Why not parse with Tika's full parser?** Type detection is enough. PDFBox and POI are the parsers, with explicit limits.

21. **What does a second upload do?** The previous file is marked `REPLACED` and deleted. Extracted history is replaced. Manual skills remain. Preferences remain.

22. **How many parse retries are allowed?** Three attempts. After that the retry endpoint returns 400.

23. **Where does authorization live?** The JWT carries the user id. Services load the profile for that id. Admin ingestion uses `hasRole('ADMIN')`.

24. **Why is logout not only a client-side delete?** The refresh token row is revoked. The access token id is written to Redis until its expiry. Without Redis, a still-valid access token would work until the 15 minute TTL. That dependency is explicit.

25. **Why BCrypt cost 12?** It is a current default that stays on the CPU for a short time and is too slow for casual offline guessing. The hash is never logged or returned.

26. **Why stateless sessions?** The API does not use cookies. CSRF protection is disabled for that reason, not because CSRF is imaginary for browser cookie apps.

27. **How does rate limiting work?** An in-memory sliding window per remote address. Auth and API limits differ. It does not read `X-Forwarded-For`, so a client cannot pick a limit bucket.

28. **What is the limitation of that limiter?** It is per process. Two instances would each allow the full budget.

29. **How are N+1 reads addressed?** Batch size 25, `@BatchSize` on child lists, and entity graphs for job-plus-company reads. Multi-list joins are avoided because Hibernate rejects multiple bag fetches.

30. **Why is `open-in-view` false?** A view render cannot accidentally open a session and hide a missing fetch. DTOs are copied inside the transaction.

31. **Why Flyway instead of `ddl-auto=update`?** Migrations are reviewable and repeatable. `validate` fails startup if an entity and the database disagree.

32. **Why `double precision` for scores and years?** The Java fields are `double`. Numeric columns would fail schema validation or require `BigDecimal` everywhere.

33. **How does the integration test run?** `ApplicationFlowTest` starts PostgreSQL 16 and Redis 7, registers a user, uploads a DOCX, sets preferences, ranks jobs, saves, applies, dismisses, and checks that a second user cannot read the resume. It is skipped when Docker is absent.

34. **Which tests do not need Docker?** Parser, PDF and DOCX extractor, invalid file, title synonyms, fingerprint classification, ranker cases, retry, and the rate limiter.

35. **What performance numbers exist?** A unit test parsed a fixture 200 times and ranked 1000 in-memory jobs once. The last recorded means were 0.340 ms per parse and 184.916 ms for that rank call. HTTP, SQL, and Redis were not measured.

36. **How would you speed ranking if the catalog grew?** Filter by normalized title or skill in SQL before scoring, and keep the same pure function for the remaining rows. The current code loads active jobs because the sample catalog is small.

37. **How is idempotent ingestion achieved?** Re-running the sample provider updates `last_seen_at` and counts unchanged rows as duplicates instead of inserting them again.

38. **What is in the recommendation response that a recruiter could audit?** Points per component, matched skills, missing required skills, preferred skills, and a sentence that names neutral components and feedback.

39. **Why cap list size at 50?** Response size and scoring work stay bounded. The cap is also the recommendation result limit.

40. **What would you not claim in an interview?** You would not claim production traffic, a complete crawl of the web, learned ranking quality, or latency numbers that were never measured. You can claim the design, the tests that ran, and the one synthetic timing run.

41. **How are passwords and tokens kept out of logs?** Auth failures return a fixed message. Refresh tokens are stored as SHA-256. Access tokens are not logged by the filter.

42. **What does the catalog version do?** Every successful ingestion increments one row. Recommendation cache keys include it, so a new job set is not served from an old cache entry.

43. **Why can two jobs share a company name and still both exist?** Dedup also requires the same title and location, or the same URL, or the same external id. Two roles at one company remain two rows.

44. **How is salary compared?** Overlap scores 1. If the candidate's minimum is above the job maximum, the score falls with the relative gap. A missing range on either side contributes a neutral 1 and a note, so unpublished salary is not a penalty.

45. **What is the async pool's failure mode?** At most 4 threads and 50 queued tasks. Further work runs on the caller. The pool does not create unbounded threads.
