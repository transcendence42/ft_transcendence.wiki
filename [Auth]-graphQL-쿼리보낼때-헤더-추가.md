인증 로직이 추가 됐습니다. 따라서, graphql에 쿼리를 보낼때 authorization 을 request header에 같이 보내야 정상 작동 합니다.

<img src="https://user-images.githubusercontent.com/22424891/125798441-4460f62e-8099-4838-81f4-568cb7d11ad4.png" height="300px"/>

위에서 access-token 값을 아래 bearer 뒤쪽에 넣어서 쿼리를 보내면 됩니다!

<img src="https://user-images.githubusercontent.com/22424891/125798553-6dd91a6a-fca6-4778-8e82-62753e44bb4a.png" height="150px"/>

```
{
  "authorization": "bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImhvbGVlIiwic3ViIjoiaG9sZWUiLCJpYXQiOjE2MjYzMzA2ODcsImV4cCI6MTYyNjkzNTQ4N30.GIqW2uCet6hIFUcTimCig4UzjXXLuQ5PRmfY7hzfyCA"
}
```