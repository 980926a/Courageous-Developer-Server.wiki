# Menu수정

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| PUT| board/menu/menuid | Menu수정|

### 요청 헤더
#### Bearer 헤더에 access 토큰 값 넣어야 함

```json
Content-Type: application/json
```
### 요청 바디

```json
{
    "menu" : "더 매운 양념치킨",
    "store" : 6
}
```

### 응답 바디

#### 성공

```json
{
    "menu": "더 매운 양념치킨",
    "store": 6,
    "menu_img": [
        {
            "id": 1,
            "menu_img": "https://courageous-bucket.s3.amazonaws.com/media/menu_upload_files/3/%EA%B0%84%EC%9E%A5%EC%B9%98%ED%82%A8.jpeg",
            "updt_dt": "2021-09-23T14:52:42.570223+09:00",
            "insrt_dt": "2021-09-23T14:52:42.570223+09:00",
            "usage_fg": "Y",
            "menu": 3
        }
    ]
}
```
