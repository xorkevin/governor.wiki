# Config Service

- POST `/api/conf/setup`
  - Request
  ```json
  {
	  "email": "<email>",
	  "password": "<password>",
	  "orgname": "<organization name>"
  }
  ```
  - Response, Status `201`, database has been initialized
  ```json
  {
    "version": "<semantic version number>",
    "orgname": "<organization name>"
  }
  ```
