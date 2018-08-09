##### 今回GPU上では```coordify```のコンテナが存在するため、データベースの作成がもう一つのコンテナを作成する（```coordify-postgres```）。また、二つのコンテナをリンクする
- データベースのコンテナの作成
  - ```docker run --name [container-name] -e POSTGRES_PASSWORD=[pwd] -d postgres```
-  link with two containers（coordify and postgres） 
	- ```docker run -p [host]:[client] --name [container-name] --link [container-name]:[hostname] [image-name]```

##### coordify-postgresのコンテナ上でpostgresデータベースの作成
- Linuxユーザーアカウントの作成とテーブルの作成
  - ```sudo adduser dbuser```
- postgresアカウントに入れ替える
  - ```sudo su - postgres```
- PostgreSQLに入る
  - ```pqsl```
  - ```postgres=#``` に入ったら、成功！！！
- \passwordコマンドでパスワード設定
  - ```\password postgres```
- データベースのアカウントの作成とパスワード設定
  - ```CREATE USER dbuser WITH PASSWORD 'password';```
- ユーザーのデータベースの作成
  - ```CREATE DATABASE exampledb OWNER dbuser;```
- dbuserの権限
  - ```GRANT ALL PRIVILEGES ON DATABASE exampledb to dbuser;```
  - ```GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO dbuser;```	
  - ```GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO dbuser;```
- ```\q``` or ```crtl + d```  to exit
- テーブルの作成 
  - ```CREATE TABLE demo_tbl(img_id VARCHAR(10), category VARCHAR(3), path TEXT);```
- テーブルの挿入
  - ```INSERT INTO demo_tbl(img_id, category, path) VALUES(‘0000_0, 'top' , 'this/is/dummy/path');```
- テーブルのチェック 
  - SELECT * FROM demo_tbl;

ここまで、できた


##### [Access PostgreSQL with Python](https://wiki.postgresql.org/wiki/Psycopg2_Tutorial)
- ```coordify```のコンテナ上では```ipython```を入力する
- 手順に従って進めて、エーラがでなければ、成功！！！

