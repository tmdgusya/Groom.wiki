## Docker 명령어

## MySQL 버전

**mySQL : 8.0.17**

## 실행 명령어

```shell
docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD={password} --name groomdb mysql:8.0.17 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
```

- **Password 는 공개하지 않겠다.**