# Config
Example configuration of the auth service:
```yaml
version: v0.1.0
mode: INFO # logging mode, values: DEBUG INFO WARN ERROR FATAL PANIC
port: 8080 # port to run the app on
baseurl: /api # base url to append to each route on the server
postgres:
  user: postgres
  password: admin
  dbname: governor
  host: gpostgres
  port: 5432
  sslmode: disable
redis:
  password: admin
  dbname: 0
  host: gredis
  port: 6379
userauth:
  issuer: governor_auth # jwt issuer
  secret: secret # secret for jwt
  duration: 15m # duration for the access token
  refresh_duration: 168h # duration for the refresh token
user:
  confirm_duration: 24h
  password_reset_duration: 24h
mail:
  username: test
  password: test
  host: gmail
  port: 1025
  from_address: gov@hack.com
```
