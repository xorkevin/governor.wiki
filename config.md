# Config
Example configuration of services:
```yaml
mode: INFO # logging mode, values: DEBUG INFO WARN ERROR FATAL PANIC
port: 8080 # port to run the app on
baseurl: /api # base url to append to each route on the server
publicdir: public
maxreqsize: 2M
alloworigins:
  - http://localhost
database:
  user: postgres
  password: admin
  dbname: governor
  host: postgres
  port: 5432
  sslmode: disable
kvstore:
  password: admin
  dbname: 0
  host: redis
  port: 6379
objstore:
  keyid: admin
  keysecret: adminsecret
  host: minio
  port: 9000
  sslmode: false
msgqueue:
  host: messenger
  port: 4222
  cluster: nss
template:
  dir: templates
mail:
  host: mail
  port: 587
  username: test
  password: test
  fromaddress: gov@xorkevin.com
  fromname: Governor
  workersize: 2
  connmsgcap: 100
  conntimeout: 4s
gate:
  issuer: governor # jwt issuer
  secret: secret # secret for jwt
user:
  accesstime: 5m # duration for the access token
  refreshtime: 4380h # duration for the refresh token
  refreshcache: 24h # duration for a session before it restarts
  confirmtime: 24h
  passwordresettime: 24h
  newloginemail: true
  passwordminsize: 8
  issuer: governor # jwt issuer
  secret: secret # secret for jwt
courier:
  cachetime: 24h
```
