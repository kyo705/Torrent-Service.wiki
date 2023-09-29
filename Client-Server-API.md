## URL API 설계

--------------------------
### login request
```
URL : /user/login
content_type : json

{
  "email" : "hi@naver.com",
  "password" : "1234"
}

```

### login response
```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "message" : "로그인 성공"
}
```
----------------------------
### logout request
```
URL : /user/logout
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
```

### logout response
```
200
content_type : json
{
  "message" : "로그 아웃 성공"
}
```
-----------------------

### user find request
```
URL : /user/find
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
```

### user find response
```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "userId" : 13,
  "email" : "hi@naver.com",
  "points" : 500,
  "role" : GENERAL
}
```

-----------------------

### user join request
```
URL : /user/join 
content_type : json

{
  "email" : "hi@naver.com",
  "password" : "1234asdf!"
}
```

### user join response
```
200
content_type : json

{
  "message" : "회원 가입 성공"
}
```

-------------------------

### user delete request
```
URL : /user/delete
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
```

### user delete response
```
200
content_type : json

{
  "message" : "회원 탈퇴 성공"
}
```
------------------------

### file upload request

```
URL : /file/upload
content_type : stream
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
upload_path_url : /user/13/file/Oppenheimer.mp4

d29ybGRfZG9taW5hdGlvbl9wbGFuLnBkZg24e533e02ec3bc40c387f1a0e460e216... (binary data)
```

### file upload response

```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "message" : "파일 업로드 성공"
}
```
-------------------------------

### file download request
```
URL : /file/download
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
download_path_url : /user/13/file/Oppenheimer.mp4
```

### file download running response
```
200
content_type : stream

d29ybGRfZG9taW5hdGlvbl9wbGFuLnBkZg24e533e02ec3bc40c387f1a0e460e216... (binary data)
```

### file download end response
```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "message" : "파일 다운로드 성공"
}
```

-----------------------------

### file metadata creation request
```
URL : /file/metadata/create
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "userId" : 13,
  "subject" : "오펜하이머(번역)",
  "description" : "최신 영화 오펜하이머 번역본 고화질, 믿고 다운받으세요",
  "price" : 3000,
  "fileName" : "Oppenheimer.mp4",
  "size" : 1024
}
```

### file metadata creation response
```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "message" : "파일 메타데이터 생성 성공"
}
```

---------------------------

### file metadata findAll request
```
URL : /file/metadata/search/all
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "offset" : 0,
  "size" : 10
}
```

### file metadata findAll response
```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

[
  {
    "id" : 0,
    "userId" : 13,
    "price" : 3000,
    "path" : "/user/13/file/Oppenheimer.mp4",
    "subject" : "오펜하이머(번역)",
    "description" : "최신 영화 오펜하이머 번역본 고화질, 믿고 다운받으세요",
    "size" : 1024,
    "createdTimestamp" : 10000000000,
    "downloadCnt" : 15,
    "state" : "AVAILABLE"
  },
  {
    "id" : 1,
    "userId" : 3,
    "price" : 1000,
    "path" : "/user/3/file/alone.mp4",
    "subject" : "Alone-이하이",
    "description" : "이하이 신곡 Alone 피처링 쿠기",
    "size" : 1024,
    "createdTimestamp" : 10100000000,
    "downloadCnt" : 25,
    "state" : "AVAILABLE"
  },
  {
    "id" : 2,
    "userId" : 10,
    "price" : 500,
    "path" : "/user/10/file/스파이더맨.mp4",
    "subject" : "스파이더맨",
    "description" : "스파이더맨 재밌음. ",
    "size" : 1024,
    "createdTimestamp" : 1025000000,
    "downloadCnt" : 15,
    "state" : "AVAILABLE"
  },
  {
    "id" : 3,
    "userId" : 13,
    "price" : 1500,
    "path" : "/user/13/file/metrix.mp4",
    "subject" : "메트릭스 1편",
    "description" : "고전 영화 메트릭스. 우리가 사는 현실이 알고보니 메트릭스 안?",
    "size" : 1024,
    "createdTimestamp" : 10300000000,
    "downloadCnt" : 15,
    "state" : "AVAILABLE"
  },
  {
    "id" : 4,
    "userId" : 13,
    "price" : 1500,
    "path" : "/user/13/file/metrix2.mp4",
    "subject" : "메트릭스 2편",
    "description" : "고전 영화 메트릭스. 우리가 사는 현실이 알고보니 메트릭스 안?",
    "size" : 1024,
    "createdTimestamp" : 10370000000,
    "downloadCnt" : 15,
    "state" : "AVAILABLE"
  }
]
```

-------------------------------

### file metadata searchBySubject request

```
URL : /file/metadata/search/subject
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "subject" : "메트릭스",
  "offset" : 0
}
```

### file metadata searchBySubject response

```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

[
  {
    "id" : 3,
    "userId" : 13,
    "price" : 1500,
    "path" : "/user/13/file/metrix.mp4",
    "subject" : "메트릭스 1편",
    "description" : "고전 영화 메트릭스. 우리가 사는 현실이 알고보니 메트릭스 안?",
    "size" : 1024,
    "createdTimestamp" : 10300000000,
    "downloadCnt" : 15,
    "state" : "AVAILABLE"
  },
  {
    "id" : 4,
    "userId" : 13,
    "price" : 1500,
    "path" : "/user/13/file/metrix2.mp4",
    "subject" : "메트릭스 2편",
    "description" : "고전 영화 메트릭스. 우리가 사는 현실이 알고보니 메트릭스 안?",
    "size" : 1024,
    "createdTimestamp" : 10370000000,
    "downloadCnt" : 15,
    "state" : "AVAILABLE"
  }
]
```

-------------------------------

### file metadata searchByUser request

```
URL : /file/metadata/search/user
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "userId" : 13,
  "offset" : 0
}
```

### file metadata searchByUser response

```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

[
  {
    "id" : 0,
    "userId" : 13,
    "price" : 3000,
    "path" : "/user/13/file/Oppenheimer.mp4",
    "subject" : "오펜하이머(번역)",
    "description" : "최신 영화 오펜하이머 번역본 고화질, 믿고 다운받으세요",
    "size" : 1024,
    "createdTimestamp" : 10000000000,
    "downloadCnt" : 15,
    "state" : "AVAILABLE"
  },
  {
    "id" : 3,
    "userId" : 13,
    "price" : 1500,
    "path" : "/user/13/file/metrix.mp4",
    "subject" : "메트릭스 1편",
    "description" : "고전 영화 메트릭스. 우리가 사는 현실이 알고보니 메트릭스 안?",
    "size" : 1024,
    "createdTimestamp" : 10300000000,
    "downloadCnt" : 15,
    "state" : "AVAILABLE"
  },
  {
    "id" : 4,
    "userId" : 13,
    "price" : 1500,
    "path" : "/user/13/file/metrix2.mp4",
    "subject" : "메트릭스 2편",
    "description" : "고전 영화 메트릭스. 우리가 사는 현실이 알고보니 메트릭스 안?",
    "size" : 1024,
    "createdTimestamp" : 10370000000,
    "downloadCnt" : 15,
    "state" : "AVAILABLE"
  }
]
```
-------------------------------

### file metadata updating request
```
URL : /file/metadata/update
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "userId" : 13,
  "requiredFileId" : 100,
  "price" : null,
  "subject" : "오펜하이머(수정본)",
  "description" : "크리스토퍼 놀란 감독의 열두 번째 장편 영화로, 줄리어스 로버트 오펜하이머가 미국의 핵개발 프로젝트인 맨해튼 계획에 참여하여 원자폭탄을 개발한 역사에 대한 전기 영화다."
}
```
### file metadata updating response

```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "message" : "파일 메타데이터 업데이트 성공"
}
```

-------------------------------

### file metadata deleting request

```
URL : /file/metadata/delete
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "userId" : 15,
  "fileId" : 100
}
```

### file metadata deleting response

```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "message" : "파일 메타데이터 업데이트 성공"
}
```

-------------------------------

### file purchasing request

```
URL : /payment/file/purchase
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "userId" : 13,
  "fileId" : 100
}
```

### file purchasing response

```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "downloadFilePath" : "user/30/file/mission_impossible.mp4"
}
```

-------------------------------

### authority purchasing request

```
URL : /payment/authority/purchase
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "userId" : 13,
  "role" : "UPLOADER"
}
```

### authority purchasing response

```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "message" : "UPLOADER 권한 구매 성공"
}
```

-------------------------------

### point charging request

```
URL : /payment/point/charging
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "userId" : 13,
  "addingPoints" : 1000
}
```

### point charging response

```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "message" : "1000 포인트 충전 완료"
}
```

---------------------------

### file refund request

```
URL : /payment/point/charging
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "downloadFilePath" : "user/13/file/metrix.mp4"
}
```

### file refund response

```
200
content_type : json
session_id : 6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm

{
  "message" : "환불 완료"
}
```
