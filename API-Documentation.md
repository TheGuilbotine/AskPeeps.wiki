# API-Routes

This app uses the following API routes to dynamically update the page to create a modern feeling experience for users asking and responding to questions.

## Questions

* Logged-in and Logged-out users can see a Question Feed where each Question has a Response Feed

  * `GET /api/questions`
  * `GET /api/questions/:id/responses`

* A logged-in user may Ask, Update or Delete a Question, removing or updating it on/from the Question Feed without causing a refresh/redirect.

  * `POST /api/users/:id/questions/`
  * `PUT /api/users/:id/questions/:id`
  * `DELETE /api/users/:id/questions/:id`


## Responses

* A logged-in user can Add, Update, or Delete a Response on a Question with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/questions/:id/responses`
  * `PUT /api/questions/:id/responses/:id`
  * `DELETE /api/questions/:id/responses/:id`