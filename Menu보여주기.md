# Menu보여주기

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET| board/menu | Menu보여주기|

### 요청 헤더
#### Bearer 헤더에 access 토큰 값 없어도 가능

```json
Content-Type: application/json
```
### 요청 바디

```json

```

### 응답 바디

#### 성공

```json
[
    {
        "menu": "간장치킨",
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
]
```
