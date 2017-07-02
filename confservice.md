# Conf Service

- `POST /api/conf/setup`
  - Request
  ```json
  {
    "username": "<username for admin>",
    "password": "<password for admin>",
	  "email": "<email of admin>",
	  "first_name": "<first name>",
	  "last_name": "<last name>",
	  "orgname": "<organization name>"
  }
  ```
  - Response, Status `201`
  ```json
  {
    "username": "<username>",
	  "first_name": "<first name>",
	  "last_name": "<last name>",
	  "version": "<version string>",
	  "orgname": "<organization name>"
  }
  ```
