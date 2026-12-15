# GitHub and resume text

Use this wording as written. It describes the code in this repository and does not add users, traffic, or latency numbers.

## Repository description

A Java API that reads a PDF or DOCX resume, keeps a labeled sample job list (or optional public job APIs), and explains why each job ranked where it did.

## Topics

`java` `spring-boot` `postgresql` `redis` `jwt` `flyway` `docker` `recommendation-engine` `resume-parser` `openapi`

## Resume entry

**TalentMatch — Resume-based job discovery API**  
Java 21, Spring Boot, PostgreSQL, Redis, Flyway, Docker

- Signed people in with short-lived JWTs and rotating refresh tokens, and kept one account from reading another account's resume or applications.
- Read PDF and DOCX resumes with size and format checks, and left a field blank when the file never said it.
- Pulled jobs through a provider interface, retried timeouts, and collapsed duplicates that shared an external id, a URL, or the same company, title, and location.
- Ranked jobs with a weighted score and sent back the breakdown, the skills that matched, and the required skills that did not.
- Tested parsing, ranking, and deduplication with JUnit. The end-to-end test starts PostgreSQL and Redis in Docker when Docker is available.

## LinkedIn

I built TalentMatch because job matching is easy to fake and hard to explain. The API takes a PDF or DOCX resume, extracts only what the text actually says, and ranks jobs with a weighted score, a skill breakdown, and the gaps. The sample jobs in the repo are labeled as sample data. Real boards are optional and use public APIs. It is Spring Boot, PostgreSQL, and Redis. It is not a machine-learning project.

## Walkthroughs

The two-minute explanation, the five-minute explanation, the architecture walkthrough, and the ranking walkthrough are in [interview-preparation.md](interview-preparation.md).

## Publication checklist

- [x] Public repository: https://github.com/manikandanvijayakumarofficial-swe/talent-match
- [x] `.env` is not in the repository. `.env.example` is.
- [x] Description and topics are set on the public repository.
- [x] Document that `JWT_SECRET` is required and is not stored in the repository. See [security.md](security.md).
- [x] On a machine with Docker, `docker compose up --build` reached a healthy API, and `ApplicationFlowTest` passed (1 test, 0 failures).
- [x] GitHub Actions is green for the first publish: [run 49527709095](https://github.com/manikandanvijayakumarofficial-swe/talent-match/actions/runs/49527709095). The workflow runs `mvn -B verify` on Ubuntu.
- [x] No badges or numbers for traffic, users, or latency.
