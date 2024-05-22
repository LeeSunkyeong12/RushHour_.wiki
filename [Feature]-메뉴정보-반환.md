### 개요
로그인 성공 시 반환되는 roomCode를 기준으로 테마 리스트(번호)를 반환합니다.

#### Request
| 메서드  | 요청 URL     |
| ---- | ---------- |
| POST | /api/v1/theme |

#### Request Syntax
```null
curl -X POST https://{SERVER_URL}/api/login \
  -H "Authorization: {token}" \
  -d '{ \
      	"roomCode": "rushhour",
      }'
```

##### Request Elements
| 파라미터 | 타입     | 필수여부 | 설명     |
| ---- | ------ | ---- | ------ |
| roomCode   | String | 필수   | 매장 코드 |

---


#### Response
##### Response Elements

| 파라미터          | 타입      | 필수여부 | 설명              |
| ------------- | ------- | ---- | --------------- |
| ifroomCodeY   | boolean | 필수   | DB에 있는 roomCode 확인 |
| themeName    | String  | 필수   | roomCode의 테마 리스트 반환 |
| status        | String  | 필수   | 페이지 응답 HTTP 코드  |
| statusmessage | String  | 필수   | 페이지 응답 결과       |


##### Response Syntax
1. When succeed
```json
{
  "ifroomCodeY" : True,
  "themeName" : ["전생연분", "녀", "하루끝", "빔프로젝트", "미끼"],
  "status" : "200",
  "statusMessage" : "Success"
}
```

2. When failed
```json
{
  "ifroomCodeY" : False,
  "status" : "{statusCode}", // 공통 에러 포맷에 따름, `wiki` 참조
  "statusMessage" : "{StatusMessage}" // 공통 에러 포맷에 따름, `wiki` 참조
}
```