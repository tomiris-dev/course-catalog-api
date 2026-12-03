# Course Catalog API

Standalone FastAPI backend for a course catalog: describes a course with a Pydantic model, implements course list and single course routes, with filtering, sorting, and pagination.

## How to run

1. Create a virtual environment.
   ```bash
   python -m venv .venv
   ```
2. Activate the environment.
   ```bash
   For Windows (PowerShell): .venv\Scripts\Activate.ps1
   ```
3. Install dependencies.
   ```bash
    pip install -r requirements.txt
   ```
4. Start the dev server.
   ```bash
   fastapi dev main.py
   ```
5. Open the interactive documentation at http://127.0.0.1:8000/docs

## What was verified

- `GET /` returns `{"message": "Course Catalog API is running"}`

- `GET /courses` returns 6 courses. `ai-integration` first (32 likes), `api-design` last (11)

- `GET /courses?is_effective=true` returns 2 courses: `ai-integration`, `api-design`

- `GET /courses?is_effective=false` returns 4 courses: `modern-frontend`, `web-security`, `backend-fastapi`, `databases-postgresql`

- `GET /courses?sort=title` returns 6 courses alphabetically by title

- `GET /courses?page=2&page_size=2` returns `web-security` and `backend-fastapi`

- `GET /courses/web-security` returns the single course `web-security`

- `GET /courses/nope` returns 404 error with `{"detail": "Course not found"}`

# Lab5

FastAPI backend for the course catalog. Serves courses and accepts likes and enrollments.

## Running

```bash
cd course-catalog-api
.venv\Scripts\Activate.ps1
fastapi dev main.py
```

The API is available at `http://localhost:8000`. The interactive docs are at `/docs`.

## What changed

### CORS

The frontend at `http://localhost:3000` is allowed to read responses from this API. Without this permission the browser hides the response from JavaScript, even if the server itself answered 200.

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

`allow_origins` contains _origins_ - scheme, host and port, with **no path and no trailing slash**. `http://localhost:3000/` (with a slash) matches nothing and would block every request from the page.

### camelCase in JSON

Python code stays in `snake_case`; Pydantic renames fields in JSON. All models inherit from `CamelModel`:

```python
class CamelModel(BaseModel):
    model_config = ConfigDict(
        alias_generator=to_camel,
        validate_by_name=True,
        validate_by_alias=True,
    )
```

- `alias_generator=to_camel` - each field gets a camelCase alias (`is_effective` -> `isElective`).
- `validate_by_name=True` - accepts the Python field name when constructing objects (this is why `data.py` still uses `is_effective=True`).
- `validate_by_alias=True` - accepts the alias as well.

Query parameters are **not** affected by aliases: the filter still uses `?is_effective=true`.

### New routes

#### `POST /courses/{course_id}/like`

Increments the like counter and returns the updated course. Returns `404` if the course does not exist.

Example:

```
POST /courses/web-security/like
-> 200
{"id": "web-security", "title": "Web Security Essentials", "description": "...",
 "credits": 4, "isElective": false, "likes": 22}
```

#### `POST /enrollments`

Accepts a JSON body with `courseId` and `studentName`, creates an enrollment record and returns it with an assigned `id`. Returns `404` if the course does not exist, `422` if `studentName` is shorter than 2 characters.

Example success:

```
POST /enrollments
{"courseId": "web-security", "studentName": "Aigerim"}
-> 201
{"courseId": "web-security", "studentName": "Aigerim", "id": 1}
```

Example validation error:

```
POST /enrollments
{"courseId": "web-security", "studentName": "A"}
-> 422
{"detail": [{"loc": ["body", "studentName"], "msg": "String should have at least 2 characters", "type": "string_too_short"}]}
```

#### `GET /enrollments`

Returns all enrollments (in memory - reset on server restart).

Example:

```
GET /enrollments
-> 200
[{"courseId": "web-security", "studentName": "Aigerim", "id": 1}]
```

## In-memory storage

Likes and enrollments live in server memory (`ENROLLMENTS` list in `main.py`, `likes` field on `Course` in `data.py`). Every restart of `fastapi dev` resets them to their initial values. Persistent storage will be added later (PostgreSQL, weeks 6–7).

# Lab 7

Backend of the course catalog: FastAPI, SQLAlchemy 2.1, PostgreSQL, and Alembic migrations (Labs 4-7 of "Advanced Web Technologies").

## How to run

You need Python 3.11 or newer and PostgreSQL 16 or newer.

Once, as the `postgres` superuser, create the role and the database:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

Then, from the project folder, run the following commands:

```bash
# 1. Environment and dependencies
python -m venv .venv
source .venv/bin/activate  # On Windows use: .venv\Scripts\activate
pip install -r requirements.txt

# 2. Environment variables
# Copy the example file (on Windows use: copy .env.example .env)
cp .env.example .env

# 3. Migrations and seed data
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql

# 4. Run the server
fastapi dev main.py
```

API documentation: http://localhost:8000/docs.
The password 'change-me' is for teaching; in a real project, passwords are never put into the repository.

## What changed in the API

- **Data storage:** Data is now stored in a PostgreSQL database and survives server restarts (unlike the in-memory lists from Lab 5).
- **Enrollment contract:** `POST /enrollments` now requires `studentId` (an integer) instead of `studentName`. A student must be created first via `POST /students`.
- **New routes:**
  - `POST /students` — creates a new student.
  - `GET /enrollments` — returns the list of enrollments with student names and course titles using a JOIN.
  - `GET /stats/courses` — shows how many students are enrolled in each course, including courses with zero enrollments.
- **Course level:** Added a `level` field to courses (beginner, intermediate, advanced) and a `?level=` query parameter to the `GET /courses` filter.
- **Error handling:** Database constraint violations are now caught and mapped to HTTP 409 (Conflict) or 404 (Not Found) instead of returning 500 Internal Server Error.

## Migrations

| Command                                     | What it does                                                |
| ------------------------------------------- | ----------------------------------------------------------- |
| `alembic upgrade head`                      | applies all the missing migrations                          |
| `alembic downgrade -1`                      | rolls back the last migration                               |
| `alembic current`                           | shows the version of the database                           |
| `alembic history`                           | shows the chain of migrations                               |
| `alembic revision --autogenerate -m "text"` | writes a draft from models vs. database                     |
| `alembic check`                             | reports whether the models and the database have diverged   |
| `alembic upgrade 0001:0002 --sql`           | prints the SQL of a migration without running it            |
| `alembic stamp head`                        | marks the database as up to date without running migrations |

## Experiment log

| #   | Experiment                                                | What I saw                                                                                                | Cause                                                                                                                                       | How I fixed it                                                                                   |
| --- | --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| 1   | The `uq` template in naming convention changed            | `check_models.py` showed different names (e.g., `students_email_unique` instead of `students_email_key`). | The naming convention template in `db.py` didn't match the actual database constraint names.                                                | Restored the original template `%(table_name)s_%(column_0_N_name)s_key`.                         |
| 2   | Min length removed from `StudentIn`, name "N"             | Server returned 500 Internal Server Error. Traceback showed `CheckViolation` on `students_name_check`.    | The request passed Pydantic validation but was rejected by the database `CHECK` constraint. The constraint was not in our error dictionary. | Restored `Field(min_length=2)` in `schemas.py`.                                                  |
| 3   | A typo in a constraint name in the dictionary             | Server returned 500 Internal Server Error. Traceback showed the real name was `students_email_key`.       | The key in `CONSTRAINT_ERRORS` didn't exactly match the database constraint name.                                                           | Fixed the key back to `students_email_key`.                                                      |
| 4   | `title` without NOT NULL in the database, `alembic check` | `alembic check` failed with `Detected NOT NULL on column 'courses.title'`.                                | Someone manually altered the database schema, making it different from the model.                                                           | Ran `ALTER TABLE courses ALTER COLUMN title SET NOT NULL;` in psql.                              |
| 5   | Automatic migration 0002 on existing data                 | `alembic upgrade` failed with `NotNullViolation: column "level" contains null values`.                    | Alembic tried to add a non-nullable column to a table that already had rows, so it didn't know what value to put.                           | Split the migration into 3 steps: add as nullable, fill with `UPDATE`, then alter to `NOT NULL`. |
| 6   | `import models` commented out in `env.py`                 | `alembic revision --autogenerate` generated a migration to drop all tables (`op.drop_table...`).          | Without importing `models`, SQLAlchemy metadata was empty, so Alembic thought the database had extra tables.                                | Uncommented `import models` in `env.py` and deleted the bad migration file.                      |
| 7   | A `phone` field in the model without a migration          | `alembic check` failed with `Detected added column 'students.phone'`.                                     | The model was updated, but no migration was generated to reflect the change in the database.                                                | Removed the `phone` field from the model for this experiment.                                    |
| 8   | Two migrations from one revision                          | `alembic upgrade head` failed with `Multiple head revisions are present`.                                 | Two developers created migrations from the same base revision (`0002`), creating two parallel heads.                                        | Ran `alembic merge heads -m "..."` to create a merge migration.                                  |

## Decisions

- **Why is the API response chosen by the constraint name rather than by SQLSTATE?**
  SQLSTATE only shows the _type_ of error (e.g., 23505 for uniqueness). But we have two unique constraints (email and enrollment). The constraint name is unique and tells us exactly _which_ rule was violated.
- **Why is it better to catch the error after `commit()` than to check with a `SELECT` in advance?**
  Checking in advance (e.g., "does this email exist?") creates a race condition: between the check and the insert, another request might take the same email. It's better to try the insert and handle the database's rejection (EAFP principle).
- **Why is a like incremented with `UPDATE courses SET likes = likes + 1` rather than by reading the number into the program?**
  If two users like a course at the same time, reading the value, incrementing it in Python, and saving it back can cause a "lost update". The database engine handles `likes + 1` atomically, preventing lost updates.
- **Why is migration 0002 split into three steps?**
  Because the table already had data. We can't add a `NOT NULL` column without a default value to a table with rows. We add it as nullable, fill it with data, and then make it `NOT NULL`.

## Migration 0002 self-check

| What to check         | Result                                                                                             |
| --------------------- | -------------------------------------------------------------------------------------------------- |
| **Goal and steps**    | Yes. The goal is to add `level`. Steps: add nullable, fill data, make NOT NULL.                    |
| **Data**              | Existing rows were filled with 'beginner'/'intermediate' based on `is_elective`.                   |
| **Renames and drops** | No renames or drops in this migration.                                                             |
| **Rollback**          | Yes, `downgrade` drops the `level` column. Acceptable for this training project.                   |
| **Verification**      | SQL from `--sql` was read. Upgrade -> downgrade -> upgrade cycle tested. `alembic check` is clean. |
| **History**           | Single head. Migration is committed together with the model changes.                               |
| **Application**       | `CourseOut` schema and `seed.sql` updated. Filter `?level=` added.                                 |

# Laboratory work 8: GraphQL Alongside REST

## How to run

You need Python 3.11 or newer and PostgreSQL 16 or newer.

Once, as a PostgreSQL administrator, create the role and database:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

From the project folder, create the environment, install dependencies, configure the database, and start the API:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
fastapi dev main.py
```

REST docs: http://localhost:8000/docs. GraphiQL: http://localhost:8000/graphql. The password `change-me` is for training; real passwords don't go into a repository.

## What changed in the API

- Enrollment, student-creation, and like rules live in `services.py`. `problem.py` translates expected service errors and HTTP errors into RFC 9457 Problem Details with the `application/problem+json` content type.
- Strawberry serves GraphQL at `/graphql`; opening the address in a browser shows GraphiQL, where queries can be written and checked against the schema.
- `enroll` and `likeCourse` mutations return expected rule failures in `data.*.userErrors`. Query-validation and unexpected execution errors are returned in `errors`; an unexpected resolver error is masked as `Unexpected error.`.
- `X-SQL-Queries` reports the number of SQL statements executed for each HTTP request and makes the N+1 problem measurable.
- GraphQL limits query depth to 5 and aliases to 10, validates `limit` to the range 1–100, parses student IDs before querying, and masks unexpected internal errors. `GRAPHQL_INTROSPECTION` controls whether schema introspection is enabled.
- `GET /students/{student_id}` and `GET /students/{student_id}/enrollments` provide the REST data for the My courses screen.

## Example queries

The My courses query (set Variables to `{"id": "2"}`):

```graphql
query MyCourses($id: ID!) {
  student(id: $id) {
    name
    enrollments {
      id
      course {
        title
        credits
        level
      }
    }
  }
}
```

The enroll mutation (set Variables to `{"input": {"courseId": "web-security", "studentId": "3"}}`):

```graphql
mutation Enroll($input: EnrollInput!) {
  enroll(input: $input) {
    enrollment {
      id
      enrolledAt
      course {
        title
      }
    }
    userErrors {
      code
      message
    }
  }
}
```

Successful response:

```json
{
  "data": {
    "enroll": {
      "enrollment": {
        "id": "13",
        "enrolledAt": "2026-11-25T23:26:26.089545+05:00",
        "course": { "title": "Web Security Essentials" }
      },
      "userErrors": []
    }
  }
}
```

Repeated enrollment response:

```json
{
  "data": {
    "enroll": {
      "enrollment": null,
      "userErrors": [
        {
          "code": "ALREADY_ENROLLED",
          "message": "Student is already enrolled in this course"
        }
      ]
    }
  }
}
```

Enrollment IDs and timestamps are generated by the database and differ between runs.

## REST vs GraphQL comparison

Measurements are for student 2 and the starting data.

| Criterion                                 | REST                                                           | GraphQL                                                                                                         | Source                           |
| ----------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| Requests and rounds per screen            | 5 requests, 2 rounds                                           | 1 request, 1 round                                                                                              | `measure.py`                     |
| Bytes in the responses                    | 1147                                                           | 339                                                                                                             | `measure.py`                     |
| SQL queries per screen                    | 5                                                              | 3                                                                                                               | `measure.py`, `X-SQL-Queries`    |
| SQL growth with more students             | The joined enrollments endpoint uses one SQL query per request | Before DataLoaders: 7/7 queries for 3 students and 27/24 for 20; after DataLoaders: 3/3 at both sizes           | `try_n_plus_1.py`                |
| Error in the query text                   | REST reports a missing resource with 404 Problem Details       | HTTP 200 with `data: null` and an `errors` entry                                                                | Experiments 1 and 8              |
| Expected rule error (repeated enrollment) | HTTP 409 Problem Details, type `already-enrolled`              | HTTP 200 with `userErrors[0].code = ALREADY_ENROLLED`                                                           | Steps 1 and 4                    |
| HTTP cache                                | GET routes can be cached by URL and HTTP cache rules           | POST requests are not normally cached; a GraphQL GET query can be cached, while mutations with GET are rejected | Lecture section 14, experiment 3 |
| Protection from expensive queries         | Fixed route shapes                                             | Depth 5, at most 10 aliases, bounded `limit`, checked IDs, masked internal errors, configurable introspection   | Experiments 6 and 7              |

**Conclusion.** REST is a good fit for fixed resources and standard GET caching, and its joined enrollment response stays at one SQL query. For a nested screen whose client needs only selected fields, GraphQL reduced this measurement from 5 requests over 2 rounds and 1147 bytes to 1 request over 1 round and 339 bytes. Lazy loading initially grew to 27 and 24 SQL queries for 20 students; request-scoped DataLoaders brought both queries back to 3. GraphQL therefore suits flexible nested screens when its query limits and error handling are enabled.

## Experiment log

| #   | Experiment                                                                           | What I saw                                                                                                                                                                                                                                                                                                     | Cause                                                                                                                                             | How I fixed it                                                                  |
| --- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1   | A typo in a field name and an argument in `snake_case`                               | HTTP 200, `data: null`, and an `errors` message with `Did you mean 'title'` or `isElective`                                                                                                                                                                                                                    | GraphQL validates names against the schema before running the resolver; Strawberry exposes Python `snake_case` names as GraphQL `camelCase`       | Corrected the field and argument names                                          |
| 2   | Removed `\| None` from the `course` query and requested a nonexistent course         | `data: null`; `Cannot return null for non-nullable field Query.course.` with path `["b"]`                                                                                                                                                                                                                      | The schema's `!` promised a non-null result; the failure nulled the nearest nullable parent and discarded the other alias too                     | Restored `CourseType \| None`                                                   |
| 3   | Sent a mutation with GET                                                             | The read query returned 200; the mutation returned 400 text `mutations are not allowed when using GET`; likes stayed at 11                                                                                                                                                                                     | GET is safe and may be repeated or cached, so mutations must not run through it                                                                   | Sent changes with POST                                                          |
| 4   | Measured nested queries with 3 and then 20 students                                  | Before batching: 7/7 SQL queries for 3 students, 27/24 for 20; GraphiQL still returned one response                                                                                                                                                                                                            | Lazy relationship loading issued separate SQL for each object; the response and HTTP status did not show the database work                        | Batched relationship loads with DataLoaders                                     |
| 5   | Returned rows from the batch query in descending database order                      | The students query failed with `expected: 3, received: 6`; the enrollments query returned wrong courses for enrollments 2, 4, 5, and 6 without an error                                                                                                                                                        | The loader assigned rows by position, but database result order did not match the keys; a matching result count can still silently misassign data | Grouped rows by their key and returned results in key order                     |
| 6   | Sent a depth-6 cycle, 12 aliases, invalid limits and IDs, and an introspection query | Without protection, the cycle and aliases ran; invalid inputs exposed database or Python errors and SQL details. With protection: depth 5 and aliases 10 were enforced, `limit` and ID errors were clear, and internal errors became `Unexpected error.`. The 12-like mutation was rejected with 0 SQL queries | Without query limits, a client controls query cost; unmasked exceptions can expose SQL, table/column names, and parameter values                  | Added the depth and alias limiters, explicit argument checks, and error masking |
| 7   | Disabled introspection and queried the schema, an ordinary field, and a typo         | `__schema` was rejected, ordinary queries still worked, and a typo still suggested `course` or `courses`                                                                                                                                                                                                       | Disabling introspection hides schema discovery but does not hide fields or authorize access to data                                               | Restored `GRAPHQL_INTROSPECTION=true`                                           |
| 8   | Broke the GraphQL query, removed the client's `errors` check, and stopped the API    | The typo produced `GraphQLRequestError: Cannot query field 'titel'`; without the check the page showed a destructuring `TypeError`; with the API stopped it showed `TypeError: fetch failed`                                                                                                                   | HTTP 200 can contain GraphQL errors; discarding them hides the cause, while a network failure has no GraphQL response                             | Restored the query and the `errors` check, then restarted the API               |

The unprotected database errors disclosed SQL text, schema names, and submitted parameter values. `Invalid ID: 'abc'` helps a client correct its request, while `Unexpected error.` is intentionally non-specific and hides internal details. Lowering the depth limit to 2 would reject the legitimate `student → enrollments → course` My courses query.

## Decisions

- The application rule and its error code are defined once in `services.py`; `problem.py` and the GraphQL resolver translate them into their own response formats. Duplicating the rule in both transports could make the two APIs disagree after a later change.
- Loaders are created in the request context so their cache cannot leak between requests or become stale across users. The batch function maps each row to its key because SQL result order is not guaranteed; assigning by position can silently return another course.
- `check_limit` and `parse_id` return actionable messages for invalid client input, while `MaskErrors` hides unexpected failures such as database exceptions. This two-layer approach helps clients fix their requests without disclosing internal SQL or schema details.

## Bonus Task 1: Validation errors as Problem Details

The `RequestValidationError` handler uses `exc.errors()` to get Pydantic's list of validation failures, then maps each item's location and message into `in`, `field`, and `detail`. A request with both a short name and an invalid email now returns 422 with `application/problem+json` and both entries in the `errors` array. The `errors` array is an extension because RFC 9457 defines common problem fields but does not require an API-specific list of invalid fields; the extension lets a client correct multiple values in one response.

## How to run

You need Python 3.11 or newer and PostgreSQL 16 or newer. Once, as a PostgreSQL administrator, create the application role and database:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

From the project folder in PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python -c "import secrets; print(secrets.token_hex(32))"
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
python seed_users.py
alembic check
fastapi dev main.py
```

Copy the printed 64-character hexadecimal value into the empty `SECRET_KEY=` line in `.env`. Replace the sample database password in `.env` if you chose a different password for `catalog_app`. Keep `.env` out of version control. `seed.sql` clears the users table as well as the catalog data, so always run `python seed_users.py` after it. REST documentation is at http://localhost:8000/docs and GraphiQL is at http://localhost:8000/graphql.

Demo accounts are for this teaching database only:

| E-mail | Role | Password |
|--------|------|----------|
| admin@example.com | admin | admin-demo-password |
| aigerim@example.com | student (student 1) | aigerim-demo-pass |
| daniyar@example.com | student (student 2) | daniyar-demo-pass |
| asel@example.com | student (student 3) | asel-demo-password |

## Access matrix

These are the results from `python try_access.py` (14 of 14 as expected). The administrator has no student profile, so the “for yourself” case does not apply.

| Request | Anonymous | Student | Administrator |
|---------|-----------|---------|---------------|
| `GET /courses` | 200 | 200 | 200 |
| `GET /me` | 401 | 200 | 200 |
| `GET /enrollments` | 401 | 403 | 200 |
| `POST /enrollments`, for yourself | 401 | 201 | — |
| `POST /enrollments`, for another | 401 | 403 | 201 |

## Open spots

Found by `scan_routes.py` and `scan_graphql.py`; these operations remain open in this lab.

| Route or field | Verdict | How to close it |
|----------------|---------|-----------------|
| `GET /` | by design: a public service health message | No need to close it. |
| `GET /courses` | by design: the catalog is public | No need to close it. |
| `GET /courses/{id}` | by design: course details are public | No need to close it. |
| `POST /courses/{id}/like` | a hole: anonymous callers can inflate the counter | Require `CurrentUser` and enforce one like per user. |
| `POST /students` | a hole: anonymous callers can create arbitrary student profiles | Require an authorized enrollment workflow and rate-limit profile creation. |
| `GET /students/{id}` | a hole: callers can enumerate names and e-mail addresses | Allow only the student who owns the profile or an administrator. |
| `GET /students/{id}/enrollments` | a hole: callers can inspect another student's course history | Allow only the owner or an administrator. |
| `GET /stats/courses` | by design: aggregate course counts are public catalog information | No need to close it. |
| GraphQL `courses` | by design: the catalog is public | No need to close it. |
| GraphQL `course` | by design: course details are public | No need to close it. |
| GraphQL `student` | a hole: callers can enumerate student profiles and names | Require the owner or an administrator, and retain field-level checks for private data. |
| GraphQL `enrollments` | a hole: callers can enumerate all enrollment records | Require an administrator. |
| GraphQL `Course.enrollments` | a hole: callers can discover enrollment records and student relationships | Restrict the field to administrators or expose only aggregate counts. |
| GraphQL `Student.enrollments` | a hole: callers can read another student's course history | Restrict the field to the owner or an administrator. |
| GraphQL `enroll` | a hole: an anonymous caller can enroll any student | Require an authenticated owner or administrator and enforce the rule in the shared service layer. |
| GraphQL `likeCourse` | a hole: an anonymous caller can inflate the counter | Require `CurrentUser` and enforce one like per user. |

## Threat table

| Where | What can break | How it is covered | How I checked |
|-------|----------------|-------------------|---------------|
| The login form | Account enumeration and timing differences help attackers guess credentials; unrestricted guessing can still brute-force passwords. | `auth.authenticate` verifies `DUMMY_HASH` for unknown e-mails and returns the same login error; no attempt limiter is implemented. | `try_auth.py` passed 6/6. With the dummy hash, unknown and known e-mails both took about 50 ms; removing it made the unknown-user path about 11.6 times faster. |
| Passwords and the key | A weak/plaintext password store or a missing/short signing key compromises stored passwords or tokens. | `users.password_hash` uses Argon2id; `SECRET_KEY` is required, at least 32 characters, and stored only in ignored `.env`. | `check_users.py` passed 4/4; experiment 1 confirmed missing and short keys are rejected and measured a 45.3 ms median Argon2id hash. |
| Token and role | Forged, expired, or mis-scoped tokens could grant access; embedding roles would delay revocation. | JWT uses HS256 with required expiry, subject, and issuer claims; the current role is loaded from the database for each authenticated request. | `try_tokens.py` passed 9/9; experiment 3 fell to 3/9 with signature verification disabled. Experiment 4 showed the same token switch between 200 and 403 after database role changes. |
| Permissions on objects | A student may read or change another student's data (BOLA), and unprotected routes or GraphQL fields may remain exposed. | REST uses `AdminUser` and `can_access_student`; GraphQL protects `me`, `students`, and nullable `Student.email`. Other open spots are documented rather than silently treated as protected. | `try_access.py` passed 14/14, `try_errors.py` passed 5/5, and `try_graphql_access.py` passed 9/9. Experiments 5–6 and both scanners demonstrated the remaining gaps. |
| Cookie and Next.js | A stolen script-readable token or a forged cookie could expose the account page. | Next.js stores the token in an `httpOnly`, `Secure`, `SameSite=Lax` cookie; `proxy.ts` checks presence and `verifySession()` asks the API to validate it. | Browser checks confirmed the flags and an empty `document.cookie`; experiment 7 showed a forged cookie was rejected until the DAL check was deliberately removed. |
| Logout and lifetime | A copied bearer token remains usable after the browser cookie is deleted. | Logout removes the browser cookie; this lab does not revoke the JWT before its 15-minute expiry. | Experiment 8 deleted the cookie and confirmed the saved token still received 200 from `GET /me`. |

Deliberately not closed:

- Login attempts are not rate-limited. A production counter should live in a shared store such as Redis or a database so several API processes see the same failures; process-local memory would reset on restart and disagree across workers. Limiting only by e-mail allows an attacker to lock out a victim, so combine account-aware throttling with source/network limits, progressive delays, and monitoring.
- Logout removes the cookie but does not revoke a copied token. For this project I would use short-lived access tokens with rotating refresh tokens stored server-side; this reduces the exposure window but adds refresh storage and rotation logic. Immediate access-token revocation would require a `jti` denylist or a per-user token version checked on every request, adding storage and a database lookup to the request path.

## Experiment log

| No. | Experiment | What I saw | Cause | How I fixed it |
|-----|------------|-------------|-------|----------------|
| 1 | No key, a short key, and Argon2id hashes | `import config` failed when `SECRET_KEY` was absent and rejected `short`; hash samples were 49.2, 44.2, and 45.3 ms (45.3 ms median), with `$argon2id$v=19$m=65536,t=3,p=4$...`. | HS256 needs a sufficiently long secret; Argon2id encodes its algorithm, version, work parameters, salt, and digest in the stored hash. | Kept `Field(min_length=32)`, generated a 64-character hex key in ignored `.env`, and stored Argon2id hashes only. |
| 2 | Login timing with and without `DUMMY_HASH` | With the dummy hash, the final 40-request medians were 50.3 ms for both unknown and known e-mails. Without it, unknown e-mail was 4.3 ms versus 50.0 ms for a known e-mail (about 11.6× faster); after restoring, medians were 50.5 and 50.4 ms. | Returning before a password hash for unknown users creates a timing signal for account enumeration. | Restored the dummy-hash verification before the generic login failure. |
| 3 | Nine token cases, then signature verification disabled | Normal validation passed 9/9. With signature validation disabled, 6 invalid-token cases became accepted and the script reported 3/9. | Signature and claim validation reject expired, wrongly signed, wrong-issuer, incomplete, edited, and unsigned tokens; subject parsing and user lookup still reject two other cases. | Restored the explicit HS256, issuer, required-claim, expiry, and subject checks; the script returned to 9/9. |
| 4 | Change database roles while reusing each token | The admin token returned 200, then 403 when demoted, and 200 after restoration. Aigerim's token returned 403, then 200 when promoted, and 403 after restoration. | Authorization reads `role` from the database on each request rather than trusting a role claim that stays unchanged in the JWT. | Restored both database roles; the trade-off is one user lookup per authenticated request. |
| 5 | Remove the owner check from `POST /enrollments` | The matrix fell to 13/14; Aigerim received 201 enrolling Daniyar in `web-security`. Removing the test row restored the database to six enrollments. | The missing `can_access_student` check allowed a caller to change another student's object by supplying their ID (BOLA). | Restored the owner check and reran the matrix at 14/14. |
| 6 | Remove field permission, then make the protected field non-nullable | Without field permission, the test fell to 7/9 and showed all four e-mails. With permission but no `| None`, it again fell to 7/9; the raw nested response became `data: null` with an error at `["enrollments", 2, "student", "email"]`. | Protecting only `Query.students` leaves alternate paths; a non-null field error bubbles up and nulls its nearest nullable parent. | Restored permission on `Student.email` itself and kept it nullable; `try_graphql_access.py` returned to 9/9 with only unauthorized e-mails null. |
| 7 | Send no cookie and a forged cookie; then remove `verifySession()` | Both normal requests redirected with 307; no cookie caused no API request, while the forged cookie caused `GET /me` to return 401. Without the DAL check the forged cookie loaded the page with 200; restoring it returned 307. | `proxy.ts` checks only whether a cookie exists; it cannot prove that the token is valid. | Restored `verifySession()` on the account page so the API validates the bearer token. |
| 8 | Reuse a saved JWT after “Log out” | The browser cookie disappeared and `document.cookie` was empty, but the JWT saved before logout still returned 200 from `GET /me`. | Deleting a client cookie does not invalidate a stateless, correctly signed token; it remains valid until its `exp` (up to 15 minutes). | Kept the cookie deletion behavior and documented that server-side token revocation is not implemented. |

## Decisions

- The user's role is read from the database on every authenticated request, not trusted from a JWT role claim. This costs a user lookup per request, but role changes take effect immediately, as experiment 4 demonstrated; this is a reasonable trade-off when immediate administrative revocation matters.
- `Student.email` is nullable so a permission error hides only the protected e-mail instead of nulling the student or the whole enrollment response. The permission belongs on the type field because a student can be reached through `student`, `students`, and `enrollments`, not only through one root query.
- `proxy.ts` sees only that a cookie exists, so a forged value passes its quick check. `verifySession()` asks the API to validate the signature, expiry, and current database user next to the protected data; experiment 7 showed that removing this check made the forged cookie sufficient to load the page.

## Bonus

For the experiment, a temporary `APIRouter(dependencies=[Depends(get_current_user)])` protected `GET /secret`. It returned 401 with `WWW-Authenticate: Bearer` and `application/problem+json` without a token, and 200 with `{"ok": true}` for a student token. `scan_routes.py` reported `GET /secret 401 200 200` and did not add it to the anonymous open list; the demonstration route was removed afterward.

The REST profile and enrollment routes, student creation, and course-like mutation should use a protected router as a safe default, with owner/admin checks retained where data belongs to a particular student. Keep `/`, the public course catalog, and aggregate course statistics outside it by design. GraphQL has a single `/graphql` endpoint, so putting the whole router behind authentication would also hide the public course queries; protect its sensitive root fields, nested fields, and mutations with GraphQL permissions and shared service-level ownership checks instead.
