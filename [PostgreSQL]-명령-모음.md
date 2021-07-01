- database 접속
```
psql database -U user
```

- user 검색
```
database=> \du
                                   List of roles
 Role name |                         Attributes                         | Member of
-----------+------------------------------------------------------------+-----------
 holee     | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
 user      | Create DB                                                  | {}
```

- table 검색

```
database=> \dt
       List of relations
 Schema | Name  | Type  | Owner
--------+-------+-------+-------
 public | alarm | table | user
 public | user  | table | user
(2 rows)
```

- description

```
database=> \d alarm
                                                 Table "public.alarm"
      Column      |            Type             | Collation | Nullable |                    Default
------------------+-----------------------------+-----------+----------+-----------------------------------------------
 PP_400_index     | integer                     |           | not null | nextval('"alarm_PP_400_index_seq"'::regclass)
 PP_400_content   | character varying           |           | not null |
 PP_400_checked   | character varying           |           | not null | false
 PP_400_type      | character varying           |           | not null | ''::character varying
 PP_400_link      | character varying           |           | not null | ''::character varying
 PP_400_userID    | character varying(200)      |           | not null |
 PP_400_title     | character varying           |           | not null |
 PP_400_createdAt | timestamp without time zone |           | not null | now()
Indexes:
    "PK_2703b0998a50afef45f0eced001" PRIMARY KEY, btree ("PP_400_index")
    "UQ_d21a310707c9069177584aae09b" UNIQUE CONSTRAINT, btree ("PP_400_userID")
```