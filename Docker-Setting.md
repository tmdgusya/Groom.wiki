## Docker 명령어

## MySQL 버전

**mySQL : 8.0.17**

## 실행 명령어

```shell
docker run -d -p 4404:3306 -e MYSQL_ROOT_PASSWORD={password} --name groomdb mysql:8.0.17 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
```

- **Password 는 공개하지 않겠다.**

- 현재 내부에서 3306 포트를 이용중이라 4404 로 변경하여 사용할 것이다.