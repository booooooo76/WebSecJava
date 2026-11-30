# Task 9 - JWT Impl: Postman screenshots

Collection: `postman/Task9-JWT.postman_collection.json` (run "0a-0c Get token" first).

| # | Request | Token | Expected |
|---|---------|-------|----------|
| 01 | GET /api/notes | USER | 200 |
| 02 | GET /api/notes/1 | USER | 200 |
| 03 | POST /api/notes | USER | 403 |
| 04 | POST /api/notes | MANAGER | 201 |
| 05 | PUT /api/notes/{id} | MANAGER | 200 |
| 06 | DELETE /api/notes/{id} | MANAGER | 403 |
| 07 | GET /api/notes | ADMIN | 200 |
| 08 | DELETE /api/notes/{id} | ADMIN | 204 |
| 09 | GET /api/notes | none | 401 |
| 10 | GET /api/notes | forged | 401 |

Screenshots: `01.png` ... `10.png` in this folder.
