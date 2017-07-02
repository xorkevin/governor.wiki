# Governor Health Service
- `/api/healthz/check`
```json
{
  "time": "<date string>",
  "errs": [
    {
      "origin": "<module origin>",
      "source": "<module source>",
      "code": "<error code>",
      "message": "<error message>"
    }
  ]
}
```
- `/api/healthz/version`
```
"<version string>"
```
- `/api/healthz/ping`
  - logs the request
```
"Pong"
```
