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
  id int PRIMARY KEY AUTO_INCREMENT,
  user_id char(20) UNIQUE NOT NULL,
  password char(15) NOT NULL,
  email char(30) NOT NULL,
  authentication bit(1) NOT NULL,
  created_at timestamp,
  updated_at timestamp
);

CREATE TABLE Post (
  id int PRIMARY KEY AUTO_INCREMENT,
  title varchar(255) NOT NULL,
  contents text,
  created_at timestamp NOT NULL,
  updated_at timestamp,
  deleted bit(1) NOT NULL,
  like_count bigint,
  author int REFERENCES User (id)
);

CREATE TABLE Comment (
  id int PRIMARY KEY AUTO_INCREMENT,
  contents text NOT NULL,
  deleted bit(1) NOT NULL,
  created_at timestamp NOT NULL,
  updated_at timestamp,
  author int REFERENCES User (id),
  post_id int REFERENCES Post (id)
);

CREATE TABLE Likes (
  id int PRIMARY KEY AUTO_INCREMENT,
  post_id int REFERENCES Post (id),
  user_id int REFERENCES User (id)
);
```