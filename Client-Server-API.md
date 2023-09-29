## URL API 설계

```
URL : /user/login

Request Body : RequestLoginDto
{
  "email" : "hi@naver.com",
  "password" : "1234"
}
```

```
URL : /user/logout

Request Body : null
```

```
URL : /user/join 

Request Body :  RequestJoinDto
{
  "email" : "hi@naver.com",
  "password" : "1234"
}
```

```
URL : /user/delete

Request Body : null
```

```
URL : /file/upload

Request Body : stream data(binary data)
```

```
URL : /file/download

Request Body : null
```

```
URL : /file/metadata/create

Request Body : RequestCreateFileMetadataDto
{
  "userId" : 100,
  "subject" : "오펜하이머(번역)",
  "description" : "최신 영화 오펜하이머 번역본 고화질, 믿고 다운받으세요",
  "price" : 3000,
  "fileName" : "Oppenheimer.mp4",
  "size" : 1024
}
```

```
URL : /file/metadata/search/all

Request Body : RequestSearchAllDto
{
  "offset" : 0,
  "size" : 10
}
```

```
URL : /file/metadata/search/user

Request Body : RequestSearchFromUserDto
{
  "userId" : 13,
  "offset" : 10
}
```

```
URL : /file/metadata/search/subject

Request Body : RequestSearchFromSubjectDto
{
  "subject" : "영화",
  "offset" : 0
}
```

```
URL : /file/metadata/update

Request Body : RequestUpdateFileMetadataDto
{
  "userId" : 13,
  "requiredFileId" : 100,
  "price" : null,
  "subject" : "오펜하이머(수정본)",
  "description" : "기존 오펜하이머 동영상의 화질 개선"
}
```

```
URL : /file/metadata/delete

Request Body : RequestDeleteFileMetadataDto
{
  "userId" : 15,
  "fileId" : 100
}
```

```
URL : /payment/file/purchase

Request Body : RequestPurchaseFileDto
{
  "userId" : 13,
  "fileId" : 100
}
```

```
URL : /payment/authority/purchase

Request Body : RequestPurchaseAuthorityDto
{
  "userId" : 13,
  "role" : GENERAL
}
```

```
URL : /payment/point/charging

Request Body : RequestChargePointDto
{
  "userId" : 13,
  "addingPoints" : 1000
}
```