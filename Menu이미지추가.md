# Menu이미지추가

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST| board/menu-img | Menu이미지추가|

### 요청 헤더

#### Bearer 헤더에 access 토큰 값 넣어야 함

```json
Content-Type: application/json
```
### 요청 바디
#### form-data 형식
```json
{
 "menu_img" : "파일.png",
 "menu" : "3"
}
```

### 응답 바디

#### 성공

```json
{
    "message": "OK",
    "fileUrl": "https://courageous-bucket.s3.amazonaws.com/media/review_upload_files/3/hotel.png"
}
```
