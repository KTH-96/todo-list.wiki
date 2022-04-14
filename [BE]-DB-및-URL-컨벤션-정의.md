### DB Table 초기 설계
![스크린샷 2022-04-05 오후 5 22 35](https://user-images.githubusercontent.com/87681380/161711075-c6f962a7-942a-4d00-bfd0-74e0f5e0f039.png)

#### 2번째 설계
![스크린샷 2022-04-06 오후 6 18 49](https://user-images.githubusercontent.com/87681380/161942031-6c4f1f15-82ed-4d6d-8616-b1cd73b376ef.png)

### DB 테이블 작성 쿼리
![스크린샷 2022-04-06 오후 6 17 42](https://user-images.githubusercontent.com/87681380/161942291-d887fccb-e886-4671-b4dd-c5b3b15545dd.png)


### URL 컨벤션 정의
![스크린샷 2022-04-05 오후 5 22 47](https://user-images.githubusercontent.com/87681380/161711083-817102e6-8f82-4e37-802b-b9014cb2df96.png)

#### 2번째 정의
![스크린샷 2022-04-06 오후 6 18 56](https://user-images.githubusercontent.com/87681380/161942078-35ff10e6-7aee-42bf-81e3-d28c88aedc89.png)

#### 최종 정의
![스크린샷 2022-04-14 오후 6 00 14](https://user-images.githubusercontent.com/87681380/163351448-f71f5180-c97e-44d8-a670-d75702a1ef97.png)



### Json mock API
```json
업데이트(PUT)
{
    "cardIndex": "3",
    "title": "테스트UPdate",
    "contents": "테스트입니다UPdate",
    "cardStatus": "DONE"
}
저장(POST)
{
    "cardIndex": "4",
    "title": "테스트UPdate",
    "contents": "테스트입니다UPdate",
    "writer": "테스터1",
    "cardStatus": "DONE"
}
```
```json
전체 조회(GET)
[
    {
        "id": 1,
        "cardIndex": 1,
        "title": "테스트1",
        "contents": "테스트입니다1",
        "writer": "얀",
        "createdTime": "2022-04-08T23:04:41.279166",
        "cardStatus": "TODO"
    },
    {
        "id": 2,
        "cardIndex": 2,
        "title": "테스트2",
        "contents": "테스트입니다2",
        "writer": "얀",
        "createdTime": "2022-04-08T23:04:41.280061",
        "cardStatus": "PROGRESS"
    },
    {
        "id": 3,
        "cardIndex": 3,
        "title": "테스트3",
        "contents": "테스트입니다3",
        "writer": "얀",
        "createdTime": "2022-04-08T23:04:41.28068",
        "cardStatus": "DONE"
    }
]
```

- 로그 -> 프론트가 백엔드
```json
{
  "title": "테스트3",
  "prevStatus": "PROGRESS",
  "currentStatus": "DONE",
  "actionStatus": "MOVE"
}
```

- 로그 -> 백엔드가 프론트
```json
{
  "title": "테스트3",
  "prevStatus": "PROGRESS",
  "currentStatus": "DONE",
  "actionStatus": "MOVE"
  "actionTime": "2022-04-08T23:04:42.28068"
}
```