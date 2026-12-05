# Task 10 - JWT Audit: Postman screenshots

Collection: `postman/Task10-JWT-Audit.postman_collection.json` (run "0. Get tokens" first).
Audit fields `createdBy` / `updatedBy` are taken from the JWT subject, never from the request body.

| # | Token | Request | Expected |
|---|---|---|---|
| 1 | USER | GET /api/notes | 200, every note has createdBy/createdAt |
| 2 | USER | GET /api/notes/1 | 200, createdBy = system |
| 3 | MANAGER | POST /api/notes (body sends createdBy=hacker) | 201, createdBy = manager |
| 4 | ADMIN | PUT /api/notes/{id} | 200, createdBy = manager, updatedBy = admin |
| 5 | ADMIN | DELETE /api/notes/{id} | 204 |
