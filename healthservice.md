# Governor Health Service

#### `GET /api/healthz/check`
- Response: Status `200`
```
"<time date string>"
```

#### `GET /api/healthz/report`
- Response: Status `200`
```json
{
  "time": "<time date string>",
  "errs": [
    {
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
