# Task 10 - JWT Audit: Postman screenshots

Collection: `postman/Task10-JWT-Audit.postman_collection.json` (run "0. Get tokens" first).
Audit fields `createdBy` / `updatedBy` are taken from the JWT subject, never from the request body.

| # | Token | Request | Result | Screenshot |
|---|---|---|---|---|
| 1 | USER | GET /api/notes | 200, every note has createdBy/createdAt | ![1](01-user-show-all-200.webp) |
| 2 | USER | GET /api/notes/1 | 200, createdBy = system | ![2](02-user-read-one-200.webp) |
| 3 | MANAGER | POST /api/notes (body sends createdBy=hacker) | 201, createdBy = manager | ![3](03-manager-create-201.webp) |
| 4 | ADMIN | PUT /api/notes/{id} | 200, createdBy = manager, updatedBy = admin | ![4](04-admin-update-200.webp) |
| 5 | ADMIN | DELETE /api/notes/{id} | 204 | ![5](05-admin-delete-204.webp) |
