# Groom Data Base Schema

## DataBase Name
```
groom
```

## DataBase Set utf8mb4
- location : vi /etc/my.cnf

```
[client] default-character-set = utf8mb4 
[mysql] default-character-set = utf8mb4 
[mysqldump] default-character-set = utf8mb4 
[mysqld] character-set-server=utf8mb4 
collation-server=utf8mb4_unicode_ci 
skip-character-set-client-handshake
```

## Table Schema

```sql
CREATE TABLE User (
  id long PRIMARY KEY AUTO_INCREMENT,
  user_id char(20) UNIQUE NOT NULL,
  password char(20) NOT NULL,
  email char(30) NOT NULL,
  created_at timestamp,
  updated_at timestamp,
);

CREATE TABLE Post (
  id long PRIMARY KEY AUTO_INCREMENT,
  title varchar(255) NOT NULL,
  contents text,
  created_at timestamp,
  updated_at timestamp,
  deleted tinyint NOT NULL,
  like_count long,
  author long REFERENCES User (id)
);

CREATE TABLE Comments (
  id long PRIMARY KEY AUTO_INCREMENT,
  contents text NOT NULL,
	deleted tinyint NOT null,
  author long REFERENCES User (id),
  post_id long REFERENCES Post (id)
);

CREATE TABLE Like (
  id long PRIMARY KEY AUTO_INCREMENT,
  post_id int long REFERENCES Post (id),
  user_id int long REFERENCES User (id)
);
```