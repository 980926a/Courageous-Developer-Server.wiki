# Menu입력

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST| board/menu | Menu입력|

### 요청 헤더
#### Bearer 헤더에 access 토큰 값 넣어야 함

```json
Content-Type: application/json
```
### 요청 바디

```json
{
    "menu" : "양념치킨",
    "store" : 6
}
```

### 응답 바디

#### 성공

```json
{
    "menu": "양념치킨",
    "store": 6,
    "menu_img": []
}
```
