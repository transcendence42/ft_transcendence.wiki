## [GraphQL] Query의 반환형 설정

<img src="https://user-images.githubusercontent.com/22424891/124224433-99d20580-db40-11eb-928f-c9d6e18d1d9c.png" height="700px" />

뚜둔 에러가 발생했다.

<img src="https://user-images.githubusercontent.com/22424891/124224553-cc7bfe00-db40-11eb-9965-06b5862fcaf3.png" height="400px" />

userID에 해당하는 알람들을 받아오고 싶었다.

```js
# alarms.service.ts
...
  async findUserAlarm(PP_400_userID: string) {
    const alarms = await Alarm.find({ PP_400_userID: PP_400_userID });
    console.log(alarms);
    return alarms;
  }
...
```

그러던중 graphql docs에서 userAlarm 정의를 보고 머리를 탁 쳤다.

```
userAlarm(
PP_400_userID: String!
): Alarm!
```

반환형이 [Alarm]! 이 아닌 Alarm!이다. 하나만 가능하다.

따라서 resolver로직에서 반환형을 고쳐주자.

- 변경전
```
...
  @Query(() => Alarm, { name: 'userAlarm' })
  findUserAlarm(@Args('PP_400_userID', { type: () => String }) PP_400_userID: string) {
    return this.alarmsService.findUserAlarm(PP_400_userID);
  }
...
```
- 변경후

```
...
  @Query(() => [Alarm], { name: 'userAlarm' })
  findUserAlarm(@Args('PP_400_userID', { type: () => String }) PP_400_userID: string) {
    return this.alarmsService.findUserAlarm(PP_400_userID);
  }
...
```

<img src="https://user-images.githubusercontent.com/22424891/124224839-5c21ac80-db41-11eb-98ff-b92e64f2cefa.png" height="700px" />