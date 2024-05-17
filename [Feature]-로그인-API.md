### 개요
이 API는 로그인 정보를 받고, 인가된 계정이라면 테마 페이지를, 아니라면 로그아웃 메시지를 반환합니다.

#### Request
| 메서드  | 요청 URL     |
| ---- | ---------- |
| POST | /api/v1/login |

##### Request Syntax
```null
curl -X POST https://{SERVER_URL}/api/login \
  -H "Authorization: {token}" \
  -d '{ \
      	"user_id": "admin", \
        "user_pw": "1234" \
      }'
```

##### Request Elements
| 파라미터 | 타입     | 필수여부 | 설명     |
| ---- | ------ | ---- | ------ |
| user_id   | String | 필수   | 로그인 id |
| user_pw   | String | 필수   | 비밀번호   |

---

#### Response
##### Response Elements

| 파라미터          | 타입      | 필수여부 | 설명              |
| ------------- | ------- | ---- | --------------- |
| iflogin       | boolean | 필수   | 로그인 성공 여부       |
| roomcode      | String  | 필수   | 각 id에 부여된 매장 코드 |
| status        | String  | 필수   | 페이지 응답 HTTP 코드  |
| statusmessage | String  | 필수   | 페이지 응답 결과       |

##### Response Syntax

1. When succeed
```json
{
  "ifLogin" : True,
  "roomCode" : "rushhour",
  "status" : "200",
  "statusMessage" : "Success"
}
```

2. When failed
```json
{
  "ifLogin" : False,
  "status" : "{statusCode}", // 공통 에러 포맷에 따름, `wiki` 참조
  "statusMessage" : "{StatusMessage}" // 공통 에러 포맷에 따름, `wiki` 참조
}
```
