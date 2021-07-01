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