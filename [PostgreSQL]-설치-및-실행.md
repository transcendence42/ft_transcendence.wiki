>  **brew 이외의 설치방법에 대해서 숙지하지 못하였기 때문에 아래 과정은 brew를 통해 설치하였습니다. 더 나은 방법이 있다면 알려주시기 바랍니다.**

# 설치
`brew install postgresql` 명령어를 실행하여 설치합니다.

설치가 끝난 뒤에는 아래 명령어로 환경 설정을 해줍니다.

```
$ pg_ctl -D /Users/<로그인 유저 이름>/.brew/var/postgres start
```
`-D DATADIR` : data directory를 가리킵니다.

# 실행

`psql postgres` 명령어를 사용하여 postgresql에 접속합니다.

postgres는 기본 데이터베이스 이름입니다.

# USER & ROLE

postgresql은 role이라는 개념을 사용하여 데이터베이스 액세스 권한을 관리합니다.<br>
즉, role은 데이터베이스 사용자 또는 데이터베이스 사용자 그룹으로 볼 수 있습니다.

role은 데이터베이스 개체(예: 테이블 또는 함수)를 소유할 수 있으며, 해당 개체에 대한 권한을 다른 role에 할당하여 해당 개체에 액세스할 수 있도록 제어할 수 있습니다.

postgresql에서 유저를 생성하려면 Superuser 권한이 있어야 합니다.<br>
postgresql에서 기본 Superuser 계정은 postgres입니다.

postgresql에 접속하여 `\du` 명령어를 입력하면 모든 role과 가지고 있는 권한을 조회할 수 있습니다.

```
postgres=# \du
                                   List of roles
 Role name |                         Attributes                         | Member of
-----------+------------------------------------------------------------+-----------
 yshin     | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
```

Superuser가 갖고 있는 ROLE에 대한 설명은 다음과 같습니다.

- Superuser: USER들을 생성하고 권한을 부여해 주는 USER
- Create role: USER가 새로운 ROLE을 정의하는 기능을 생성
- Create db: USER가 DB를 생성하는 권한을 부여하는 기능
- Replication: USER가 DB를 실시간으로 복사하는 기능

## user 생성

user는 CREATE 명령어를 통해 생성합니다.

```
CREATE USER username [[ WITH ] option [ ... ]]
 WHERE option can be:
```

유저 생성 시 사용할 수 있는 옵션은 다음과 같습니다.

- SUPERUSER | NOSUPERUSER: SUPERUSER 권한을 정의합니다. 기본값은 NOSUPERUSER 입니다.
- CREATEDB | NOCREATEDB: DATABASE를 생성할 수 있는 권한을 정의합니다. 기본값은 NOCREATEDB 입니다.
- CREATEUSER | NOCREATEUSER: 새로운 유저를 생성하는 권한을 정의합니다. 기본값은 NOCREATEUSER 입니다.
- INHERIT | NOINHERIT: DATABASE의 권한을 다른 구성원들에게 상속하는 역할을 합니다. 기본값으로 INHERIT 이 설정됩니다.
- LOGIN | NOLIGIN: USER가 LOGIN을 하는 역할을 부여합니다.
- CONNECTION LIMIT connlimit: 로그인 할 때 동시연결을 지원 하는 기능으로, default 값으로 -1(제한없음)로 설정 되어 있습니다.
- [ENCRYPTED | UNCRYPTED ] PASSWORD 'password': 'password'를 입력하고 인증이 필요 없는 경우 옵션을 생략이 가능합니다.

다음과 같이 유저를 생성하면 아무런 권한이 부여되지 않습니다.

```
CREATE USER test;
```

```
postgres=# \du
                                   List of roles
 Role name |                         Attributes                         | Member of
-----------+------------------------------------------------------------+-----------
 test      |                                                            | {}
 yshin     | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
```

## user 변경

ALTER 명령어를 실행하여 유저에 관한 정보 또는 권한을 수정할 수 있습니다.
option은 CREATE의 옵션과 같습니다.

```
ALTER USER username [ [ WITH ] option [ ... ] ];
```

### user 이름 변경

```
ALTER USER username RENAME TO 바꿀 이름;

ALTER USER test WITH PASSWORD test1;
```

### user 비밀번호 변경

```
ALTER USER username WITH PASSWORD '변경할 비밀번호'

ALTER USER test WITH PASSWORD 'test22'
```

### user 생성, 권한 변경

```
ALTER USER username WITH 옵션;

ALTER USER test WITH CREATEUSER REPLICATION;
```

## user 삭제

user는 DROP 명령어를 사용하여 삭제합니다.

```
DROP USER username;
```

# database

postgresql의 database에는 여러 개의 schema로 구성되어 있습니다.
여기서 schema는 object들의 논리적인 집합을 의미합니다.

schema는 TABLE, VIEW, SEQUENCE, SYNONYM, DOMAIN, FUNCTION 등의 개체를 그룹화 할 수 있습니다.
스키마가 다르면 동일한 데이터베이스에 동일한 이름으로 테이블을 만들 수 있습니다.

데이터베이스를 작성하면 자동으로 public라는 특별한 스키마가 작성됩니다.

## database 생성

데이터베이스는 해당 데이터베이스에 대해 CREATEDB 권한을 소유한 유저만 생성이 가능합니다.
또는 SUPERUSER 권한을 가진 유저도 생성이 가능합니다.

생성한 데이터베이스는 생성한 유저 또는 SUPERUSER 권한을 가진 유저만 접근이 가능합니다.

데이터베이스는 CREATE 명령어를 사용하여 생성합니다.

```
CREATE DATABASE databasename;
```

데이터베이스를 조회하려면 `\l` 명령어를 사용합니다.

```
postgres=# \l
                         List of databases
   Name    | Owner | Encoding | Collate | Ctype | Access privileges
-----------+-------+----------+---------+-------+-------------------
 postgres  | yshin | UTF8     | C       | C     |
 template0 | yshin | UTF8     | C       | C     | =c/yshin         +
           |       |          |         |       | yshin=CTc/yshin
 template1 | yshin | UTF8     | C       | C     | =c/yshin         +
           |       |          |         |       | yshin=CTc/yshin
 testdb    | yshin | UTF8     | C       | C     |
(4 rows)
```

데이터베이스를 생성할 때 다음의 옵션을 주어 생성할 수 있습니다.

- [[WITH] [OWNER [=] dbowner]: DATABASE를 소유하는 USER를 지정합니다. 따로 지정하지 않을 경우에는 명령을 실행시킨 USER가 주인이 됩니다.
- [TEMPLATE [=] template]: 지정한 TEMPLATE을 복제해서 미리 정의 된 표준객체를 포함한 DATABASE를 생성할 수 있습니다.
- [ENCODING [=] encoding]: DATABASE에서 사용할 ENCODING을 설정합니다. EX) SQL_ASCII
- [ LC_COLLATE [=] lc_collate ]: 컬럼과 인덱스, ORDER BY절에서 문자열에 적용되는 정렬 순서에 영향을 줍니다.
- [ LC_CTYPE [=] lc_ctype ]: 문자 분류로 대 소문자 숫자분류를 설정합니다.
- [TABLESPACE [=] tablespace]]: 지정한 TABLESPACE가 DATABASE에서 만든 개체에 사용되는 기본 테이블이 됩니다.
- [ CONNECTION LIMIT [=] connlimit ] ]: DATABASE에 동시접속 할 수 있는 것을 제한합니다. DEFAULT로 -1(제한없음) 으로 설정 되어있습니다.

## database 수정

ALTER를 사용하여 데이터베이스의 권한 등을 수정할 수 있습니다.

```
ALTER DATABASE dbname [ [ WITH ] option [ ... ] ]
 WHERE option can be:
```

ALTER에서 사용할 수 있는 옵션은 다음과 같습니다.

- CONNECTION LIMIT connlimit: DATABASE에 동시접속을 몇 개까지 가능하게 할 것인지 설정합니다. (-1일경우 무한대)

### database owner 변경

```
ALTER DATABASE dbname OWNER TO user;

ALTER DATABASE T_D2 OWNER TO TEST4;
```

### database 이름 변경

```
ALTER DATABASE dbname RENAME TO newname;

ALTER DATABASE T_D RENAME TO T_D3;
```

### database INDEX SCAN 사용 변경

```
ALTER DATABASE dbname SET ENABLE_INDEXSCAN TO OFF;

ALTER DATABASE T_D3 SET ENABLE_INDEXSCAN TO OFF;
```

## database 삭제

DROP 명령어를 사용하여 데이터베이스를 삭제할 수 있습니다.

```
DROP DATABASE dbname;
```

# 제약조건(constraint)

제약조건에는 NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY 등이 있습니다.

## CHECK

CHECK는 가장 일반적인 제약조건입니다. 특정 컬럼 값이 boolean 식에 부합하는지 체크합니다.

다음은 products 테이블에서 0보다 큰 price 값만 들어가도록 하는 테이블 생성 SQL문입니다.

```
CREATE TABLE products (
    product_no integer,
    name text,
    price numeric CHECK (price > 0));
```

## NOT NULL

해당 컬럼에 NULL이 들어올 수 없게 하는 제약조건입니다.

다음은 products 테이블에서 product_no와 name 컬럼이 NULL 값을 갖지 못하도록 하는 테이블 생성 SQL문입니다.

```
CREATE TABLE products (
    product_no integer NOT NULL,
    name text NOT NULL,
    price numeric);
```

## UNIQUE

해당 컬럼의 값이 유일하도록 하는 제약조건입니다. 해당 컬럼에 같은 값이 들어갈 수 없습니다.

다음은 products 테이블에서 product_no 값이 중복되지 않도록 하는 테이블 생성 SQL문입니다.

```
CREATE TABLE products (
    product_no integer UNIQUE,
    name text,
    price numeric);
```

## PRIMARY KEY

PRIMARY KEY 제약조건은 NOT NULL과 UNIQUE를 합친 제약조건이라고 볼 수 있습니다.
보통 id나 index에 해당 값을 지정합니다.

다음은 pruducts 테이블에서 product_no 컬럼을 PRIMARY KEY로 하여 테이블을 생성하는 SQL문입니다.

```
CREATE TABLE products (
    product_no integer PRIMARY KEY,
    name text,
    price numeric);
```

## FOREIGN KEY

FOREIGN KEY는 해당 컬럼이 다른 테이블의 PRIMARY KEY일 때 사용합니다.

다음 SQL 문에서 products 테이블의 b와 c컬럼을 foreign key로 지정했습니다. 그리고 컬럼b와 c는 products2 테이블에서 primary key인 c1과 c2가 되었습니다.

```
CREATE TABLE products (
  a integer PRIMARY KEY,
  b integer,
  c integer,
  FOREIGN KEY (b, c) REFERENCES products2 (c1, c2));
```

# TABLE

TABLE은 컬럼에 맞춰 데이터를 담을 수 있는 공간입니다.

## 테이블 생성

CREATE를 사용하여 테이블을 생성할 수 있습니다.

테이블을 생성할 때 명령을 실행하는 유저가 테이블의 소유자가 됩니다.

```
CREATE TABLE table_name ( [
  column_name1 data_type [ COLLATE collation ] [ column_constraint [ ... ] ]
  column_name2 data_type [ COLLATE collation ] [ column_constraint [ ... ] ]
  column_name3 data_type [ COLLATE collation ] [ column_constraint [ ... ] ]
  …
] )
```

다음은 테이블을 생성하는 SQL문입니다.

```
CREATE TABLE films (
    code        char(5) NOT NULL,
    title       varchar(40),
    did         integer,
    date_prod   date,
    kind        varchar(10),
    len         interval hour to minute,
    CONSTRAINT production UNIQUE(date_prod)
);
```

## 테이블 수정

ALTER를 사용하여 테이블을 수정할 수 있습니다.

```
ALTER TABLE table_name 
[ADD|DROP|ALTER|SET|RENAME] 
    column_name data_type [ COLLATE collation ] [ column_constraint [ ... ] ];
```

ADD, DROP, ALTER, SET, RENAME을 사용하여 해당 테이블의 컬럼 또는 테이블을을 수정할 수 있습니다.

- ADD: 컬럼 추가
- DROP: 컬럼 삭제
- ALTER: 컬럼 데이터 타입 변경
- SET: 테이블을 다른 tablespace나 schema로 이동
- RENAME: 테이블, 컬럼, 제약조건 이름 변경

### ADD

다음은 Distributors 테이블에 데이터타입이 varchar(50)인 address 컬럼을 추가하는 SQL문입니다.

```
ALTER TABLE distributors 
    ADD COLUMN  address     varchar(50);
```

### RENAME

다음은 Distributors 테이블에서 address 컬럼의 이름을 city로 변경하는 SQL문입니다.

```
ALTER TABLE distributors 
    RENAME   COLUMN    address   TO   city;
```

### DROP

다음은 Distributors 테이블에서 zipchk 제약조건을 삭제하는 SQL문입니다.

```
ALTER TABLE distributors
     DROP    CONSTRAINT    zipchk;
```

### SET

다음은 Distributors 테이블의 tablespace를 fasttablespace tablespace로 이동하는 SQL문입니다.

```
ALTER TABLE distributors
    SET    TABLESPACE    fasttablespace;
```

### ALTER

다음은 Distributors 테이블에서 address컬럼의 데이터 타입을 varchar(80)으로 변경하고 name컬럼의 데이터 타입을 varchar(100)으로 변경하는 SQL문입니다.

```
ALTER TABLE distributors
    ALTER COLUMN address TYPE varchar(80),
    ALTER COLUMN name TYPE varchar(100);
```

## 테이블 삭제

DROP을 사용하여 테이블을 삭제할 수 있습니다.

```
DROP TABLE [ IF EXISTS ] table_name [, ...] [ CASCADE | RESTRICT ];
```

테이블은 테이블을 소유하고 있는 유저나 SUPERUSER만 삭제할 수 있습니다.<br>
제약조건으로 CASCADE를 사용하면 테이블과 연관된 view나 object들도 함께 삭제됩니다.<br>
RESTRICT를 사용하면 해당 테이블에 다른 object가 종속되어 있는 경우 삭제되지 않습니다.

### TRUNCATE

테이블의 행만 삭제할 때 TRUNCATE를 사용합니다.

```
TRUNCATE TABLE name;
```

# SELECT

SELECT는 하나 또는 여러 개의 테이블의 컬럼을 검색할 수 있습니다.

```
SELECT [ ALL | DISTINCT [ ON ( expression [, ...] ) ] ]
    [ * | expression [ [ AS ] output_name ] [, ...] ]
    [ FROM from_item [, ...] ]
    [ WHERE condition ]
    [ GROUP BY expression [, ...] ]
    [ HAVING condition [, ...] ]
    [ WINDOW window_name AS ( window_definition ) [, ...] ]
    [ { UNION | INTERSECT | EXCEPT } [ ALL | DISTINCT ] select ]
    [ ORDER BY expression [ ASC | DESC | USING operator ] [ NULLS { FIRST | LAST } ] [, ...] 
    [ LIMIT { count | ALL } ]
    [ OFFSET start [ ROW | ROWS ] ]
```

SELECT문에서 사용할 수 있는 option은 다음과 같습니다

- SELECT ALL: 중복되는 열까지 결과값으로 출력
- SELECT DISTINCT ON: 중복되는 열들을 결과값에서 제거
- AS: alias의 약자. 선택한 column의 이름을 새로운 이름으로 지정
- FROM: 대상 테이블 지정. 하나 또는 여러 개의 테이블을 지정할 수 있음
- WHERE: 조건 부여절
- GROUP BY: 동일한 값을 가진 데이터를 집계해서 조회하고자 할 때 사용. 예를 들어, 각 부서의 평균연령, 부서의 인원이 몇 명인지를 집계해서 다른 부서와 비교할 수 있습니다.
- HAVING: GROUP BY로 그룹을 나눠 조건을 부여할 때 사용. 예를 들어, 주어진 조건을 만족하지 않은 그룹을 제거할수 있습니다.
- UNION: 열의 개수가 동일하고 타입이 동일한 2개의 SQL문을 위아래로 결합하여 반환
- INTERSECT: 교집합
- EXCEPT: 차집합
- ORDER BY: SELECT 결과 정렬 여부
- LIMIT: 쿼리결과 개수 제한
- OFFSET: 지정한 만큼 행을 건너뜀

# DML

DML(Data Manipulation Language)은 데이터를 조작어로 INSERT, UPDATE, DELETE등이 있습니다.

## INSERT

테이블에 데이터를 추가합니다.

```
INSERT INTO table_name values (col1, col2, col3, ...);

INSERT INTO products VALUES (1, 'Cheese', 9.99);
```

또는 컬럼을 명시하여 해당 컬럼에만 값을 추가할 수 있습니다.

```
INSERT INTO products (product_no, name) VALUES (1, 'Cheese');
```

하나의 INSERT문으로 여러 개의 데이터를 추가할 수도 있습니다.

```
INSERT INTO products (product_no, name, price) VALUES
   (1, 'Cheese', 9.99),
   (2, 'Bread', 1.99),
   (3, 'Milk', 2.99);
```

## UPDATE

테이블의 데이터를 수정합니다. WHERE 절을 사용하지 않으면 전체 행이 갱신되므로 주의합니다.

```
UPDATE table_name SET col = value

UPDATE products SET price = 10 
 WHERE price = 5;
```

하나의 UPDATE문으로 여러 개의 데이터를 수정할 수 있습니다.

```
UPDATE mytable 
   SET a = 5
     , b = 3
     , c = 1
 WHERE a > 0;
```

## DELETE

테이블의 데이터를 제거합니다. 역시 WHERE 절을 사용하지 않으면 전체 행이 삭제되므로 주의합니다.

```
DELETE FROM table_name;

DELETE FROM products
 WHERE price = 5;
```

---
[https://postgresql.kr/docs/9.6/user-manag.html](https://postgresql.kr/docs/9.6/user-manag.html)

[http://www.gurubee.net/postgresql/basic](http://www.gurubee.net/postgresql/basic)

[https://semtax.tistory.com/12](https://semtax.tistory.com/12)

[http://www.devkuma.com/books/pages/1200](http://www.devkuma.com/books/pages/1200)