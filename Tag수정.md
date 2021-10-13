# Tag수정

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| PUT| board/tag/tagid | Tag수정|

### 요청 헤더
#### Bearer 헤더에 access 토큰 값 넣어야 함

```json
Content-Type: application/json
```
### 요청 바디

```json
{
    "tag_content" : "500ml",
    "review" : "6",
    "type" : 2
}
```

### 응답 바디

#### 성공

```json
{
    "id": 1,
    "tag_content": "500ml",
    "type": 2,
    "color_index": 3,
    "updt_dt": "2021-10-13T10:37:08.693735+09:00",
    "insrt_dt": "2021-09-13T17:41:21.441220+09:00",
    "usage_fg": "Y",
    "review": 6
}
```
