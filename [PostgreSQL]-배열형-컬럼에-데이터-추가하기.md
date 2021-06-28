- 데이터 추가
```sql
CREATE TABLE member(
    id	     serial  PRIMARY KEY,
    name     varchar(20),
    age      integer,
    hobby    varchar(100)[]  -- 배열형 컬럼
);

-- 배열형 컬럼에 데이터 추가하기
INSERT INTO member (name, age, hobby) 
  VALUES('kim', 10, '{book, music}');
```

- 조회
```
testdb=> select * from member;
 id | name | age |    hobby
----+------+-----+--------------
  1 | kim  |  10 | {book,music}
(1 row)
```

---
[https://wwwi.tistory.com/350](https://wwwi.tistory.com/350)