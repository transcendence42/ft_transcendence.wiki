## Oauth2 이해하기

![Untitled](https://user-images.githubusercontent.com/61399588/124464156-ca2ed380-ddce-11eb-8980-c96e7e198325.png)

🔗 [42API docs](https://api.intra.42.fr/apidoc/guides/web_application_flow)

## passport 이해하기
**인증요청**에 사용되는 node module. <br>
인증 방식은 **strategy**라고 칭하며 개별 모듈로 패키지 돼있다. 어플리케이션은 어떤 strategy를 적용할지 선택할 수 있다.
- 우리는 `passport-42`를 strategy로 사용한다. 

### 인증하기
인증 요청은 `passport.authenticate()`를 호출하는 것으로 간단하며, 이때 어떤 strategy를 적용할지 명시해야 한다. (strategy는 라우트에서 사용하기 이전에 설정돼야 한다.) 
```js
app.post('/login',
  passport.authenticate('local'),
  function(req, res) {
    // If this function gets called, authentication was successful.
    // `req.user` contains the authenticated user.
    res.redirect('/users/' + req.user.username);
  });
```
기본적으로 인증이 실패하면 passport는 `401 unauthorized` 응답을 반환하며, 추가적인 라우트 핸들러를 불러오지 않는다. 인증이 성공하면 다음 핸들러가 불러와져 `req.user` 속성이 인증된 유저로 설정될 것이다. 

### 리다이렉트
요청을 인증한 뒤, 리다이렉션이 흔히 일어난다.
```js
app.post('/login',
  passport.authenticate('local', { successRedirect: '/',
                                   failureRedirect: '/login' }));
```
이 경우 리다이렉트 옵션이 기본 행위를 덮어버린다. 인증이 성공하면 유저는 홈페이지로 리다이렉션 된다. 인증이 실패하면 유저는 다시 한번 로그인 시도를 하기 위해 로그인 사이트로 리다이렉션 된다. 

🔗 [패스포트의 동작 원리와 인증 구현(ko/blog)](https://jeonghwan-kim.github.io/dev/2020/06/20/passport.html)<br>
🔗 [Passport(en/official](http://www.passportjs.org/)