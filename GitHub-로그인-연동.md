### 0. 머릿말
- 프론트, iOS 에선 [1, 2, 3, 7]번 해주시면 됩니다.
- 백엔드는 [4, 5, 6]번 하면 됩니다.
- 프론트엔드 기준으로 먼저 작성되었습니다. 

### 1. GitHub 로그인 요청 (front, ios)
- url : https://github.com/login/oauth/authorize?client_id=8f053229e25de08ed09d

- _**client_id**_ for front end = 8f053229e25de08ed09d

- _**client_id**_ for iOS = 04fb3475fc652d5304a3

### 2. GitHub에서 인증 코드를 받습니다 (front, ios)
- GitHub에서 Authorization callback URL로 code를 보내줍니다. front에서 받습니다.
- 예시) `http://localhost:3000/login/github?code=0d954f2031362da252b1`
- 프론트 로컬 기준이며 프론트도 함께 배포된다면 `http://localhost:3000 -> http://13.125.35.62` 로 변경됩니다.

<img width="531" alt="callback" src="https://user-images.githubusercontent.com/46085281/121520864-62cf6f00-ca2e-11eb-8df1-86dc0bc23ee6.png">

### 3. 인증 코드를 배포중인 백엔드 API로 보내주세요 (front, ios)
- `/api/login/github/web` for 프론트
- `/api/login/github/ios` for iOS
- 위 url로 인증 코드를 쿼리스트링으로 보내주세요. 
- 예시1 front) `http://13.125.35.62/api/login/github/web?code=0d954f2031362da252b1`
- 예시2 iOS) `http://13.125.35.62/api/login/github/ios?code=0d954f2031362da252b1`

### 4. 인증 코드로 인증 서버에서 엑세스 토큰을 받습니다 (back)

### 5. 엑세스 토큰으로 리소스 서버에서 유저정보를 가져옵니다 (back)
- 처음 접속이라면 자동 회원가입된 후, 기존 회원이라면 바로 다음 단계가 진행됩니다.
### 6. 유저정보를 바탕으로 JWT를 발행합니다 (back)
- 다음과 같은 json으로 보내드립니다.

```
{
    "data": {
        "jwt": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJzaGlvbiIsImlkIjoyLCJleHAiOjE2MjMzMzcyMDB9.675wH1zHq5wtLQ73QRLMEedKC58WgJ2u3gmAvZnJsBA",
        "token_type": "bearer"
    },
    "error": null
}
```
### 7. JWT를 요청 헤더에 담아서 보내주세요 (front, ios)
- `Authorization: Bearer {jwt}`
- 서버에서는 매 요청시 헤더에 포함된 JWT를 파싱하여 유저를 알아낼 수 있습니다. 
- 1회 요청이 끝나면 유저정보는 사라집니다. (stateless)