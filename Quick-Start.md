### Start Server
```shell
surreal start --log trace --user root --pass root file:/Users/nationtech/SurrealDB
```
### StartSurrealDB with SSl/TLS

SurrealDB doesn't run with SSL/TLS unless you explicitly start it with a certificate and a key.
You need to start surreal with the following options:
```shel
surreal start --web-crt my_certificate.crt --web-key my_certificate.key
```
### Docker

```shell
docker run --rm -p 8000:8000 -v /tmp:/tmp surrealdb/surrealdb:latest start --user root --pass root file:/tmp/my_db
docker run --rm surrealdb/surrealdb:latest sql --conn http://localhost:8000 --user root --pass root --ns test --db test

docker run --pull --rm surrealdb/surrealdb:latest help
```

