# Governor Health Service

#### `GET /api/healthz/check`
- Response: Status `200`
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


### Debug routes

#### `GET /api/healthz/version`
- Response: Status `200`
```
"<version string>"
```

#### `GET /api/healthz/ping`
- logs the request
- Response: Status `200`
```
"Pong"
```

#### `GET /api/healthz/error`
- triggers a test error
- Response: Status `400`
