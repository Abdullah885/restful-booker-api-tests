# Restful Booker API Tests (Postman + Newman)

![API Tests](https://github.com//restful-booker-api-tests/actions/workflows/api-tests.yml/badge.svg)

API test suite for the [Restful Booker](https://restful-booker.herokuapp.com) hotel booking API, built in **Postman** and run from the command line and CI with **Newman**.

## What is tested

| Folder | Requests | What it checks |
|---|---|---|
| 01 Health check | 1 | API is up |
| 02 Authentication | 2 | Token creation, wrong credentials |
| 03 Booking lifecycle | 7 | Create, get, search, update (PUT), partial update (PATCH), delete, confirm deletion |
| 04 Negative and security | 6 | Missing booking, no token, fake token, missing fields, invalid date range |

**16 requests, 45 assertions.**

## Highlights

- **Full CRUD flow:** the token and booking id are saved to variables and passed from one request to the next.
- **Fresh test data:** a pre-request script generates a new guest name, price and future dates on every run, so runs never clash.
- **JSON schema validation:** the booking response is checked against a schema (field types and date format).
- **Security checks:** update and delete are tested with no token and with a fake token.
- **Collection-level checks:** every response is checked for response time.
- **Bugs found:** 4 issues documented in [BUGS.md](BUGS.md), each with a matching test.
- **CI:** GitHub Actions runs the collection on every push and daily, and saves an HTML report.

## Run it

**In Postman:** import both files from the `postman/` folder, select the "Restful Booker - Public" environment, and run the collection with the Collection Runner.

**From the command line** (Node.js 18 or newer):

```bash
npm install
npm test
```

The HTML report is saved to `reports/api-test-report.html`.

## Project structure

```
postman/
  restful-booker.postman_collection.json
  restful-booker.postman_environment.json
BUGS.md         API issues found
.github/        CI workflow
```

## Author

Abdullah, QA Engineer (API testing, Postman, Playwright, manual testing)
