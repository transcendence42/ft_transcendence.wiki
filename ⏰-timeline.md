## 설계 및 설정
0622(수) 시작
- 페이지 설계 
- data(JSON) 설계
- DB 설계

0623(수)
- front: figma로 mockup 구현
- front: react 초기 설정
- docker-compose, react 초기 설정

0624(목)
- RESTful API vs graphql 중 graphql로 택함, graphql 문법

0625(금)
- front: chakra 포함해 cra 보일러 플레이트 재구성

0630(수)
- atomic design 논의
  - https://medium.com/backticks-tildes/visually-breaking-down-ui-components-using-atomic-design-part-1-476e1ddd73ca
- 데이터 요청 논의
  - data 호출 로직은 organisms에서 구성
  - organisms 폴더구조
    - query.tsx: data 호출 로직
    - index.tsx: view 로직
- interface, icon 따로 utils폴더내 파일로 분리

## 개발
0628(월)
- back: graphQL, postgresql, typeORM 초기 설정

0628(월) ~ 0701(목)
- front: 각 페이지별 react 코드 초안 작성

0701(목) ~ 0706(화)
- back: 각 테이블 별 entity, input, resolver 등 작성
- front: graphql 쿼리문 작성

0707(수) ~
- back: oauth2 로그인 구현 