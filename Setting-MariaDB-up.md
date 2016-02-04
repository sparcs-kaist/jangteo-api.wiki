# Setting MariaDB up

## Creating mysql account, database
- 로그인 후 다음 쿼리를 이용하여 데이터베이스를 만든다.
```SQL
CREATE DATABASE jangteo;
```
- API 서버가 이용할 계정도 만들어준다. 패스워드는 공용 비밀번호다.
```SQL
CREATE USER 'jangteo'@'localhost' IDENTIFIED BY [*'v'*_password];
```
- 그 계정이 jangteo DB를 이용할 수 있도록 허가해주자.
```SQL
GRANT ALL PRIVILEGES ON jangteo.* TO 'jangteo'@'localhost'
IDENTIFIED BY [*'v'*_password] WITH GRANT OPTION;
```

- 주변의 개발자를 찔러서 sql dump를 얻고(dump.sql이라고 하자.), dump를 import한다.
```shell
mysql -uroot < dump.sql
```
- 이제 API서버가 작동하는지 체크하자. http://localhost:3000/explorer/에서 테스트한다.