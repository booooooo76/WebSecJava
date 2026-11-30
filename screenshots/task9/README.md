# Task 9 - JWT Impl: Postman screenshots

Collection: `postman/Task9-JWT.postman_collection.json`. Tokens come from `POST /api/v1/auth/authenticate`
and are sent as `Authorization: Bearer <token>`; roles are read from the `authorities` claim.

## Collection run - 15/15 tests passed
![Runner summary](00-runner-summary.webp)

## Getting tokens
| Request | Screenshot |
|---|---|
| 0a. Get token - USER | ![0a](0a-token-user.webp) |
| 0b. Get token - MANAGER | ![0b](0b-token-manager.webp) |
| 0c. Get token - ADMIN | ![0c](0c-token-admin.webp) |

## 10 requests with different authorities
| # | Token | Request | Expected | Screenshot |
|---|---|---|---|---|
| 1 | USER | GET /api/notes | 200 | ![1](01-user-get-all-200.webp) |
| 2 | USER | GET /api/notes/1 | 200 | ![2](02-user-get-one-200.webp) |
| 3 | USER | POST /api/notes | 403 | ![3](03-user-post-403.webp) |
| 4 | MANAGER | POST /api/notes | 201 | ![4](04-manager-post-201.webp) |
| 5 | MANAGER | PUT /api/notes/{id} | 200 | ![5](05-manager-put-200.webp) |
| 6 | MANAGER | DELETE /api/notes/{id} | 403 | ![6](06-manager-delete-403.webp) |
| 7 | ADMIN | GET /api/notes | 200 | ![7](07-admin-get-all-200.webp) |
| 8 | ADMIN | DELETE /api/notes/{id} | 204 | ![8](08-admin-delete-204.webp) |
| 9 | none | GET /api/notes | 401 | ![9](09-no-token-401.webp) |
| 10 | forged | GET /api/notes | 401 | ![10](10-forged-token-401.webp) |
