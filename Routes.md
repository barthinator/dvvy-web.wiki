### Authorization Routes
`/auth/google` (GET) - For Passport Authentication

`/auth/google/callback` (GET) - For redirecting the user after Google authentication

`/api/logout` (GET) - For logging out the current user, terminating the session

`/api/current_user` (GET) - To return the current logged in user

### Billing Routes

`/api/stripe` (POST) - Asynchronous function that requires login, and also a stripe id passed into the id of the body. The user is then added 5 credits to there model and saved.

### Survey Routes

--- THESE EXIST BUT MAY BE DELETED ---

`/api/surveys` (POST) - Requires login and credits, then creates a new survey from the object that is passed into the body and creates a new mailer to send out the survey to each recipients email address

`/api/surveys/thanks` (GET) - Response made after voting from email

`/api/surveys/webhooks` (POST) - Not implemented.