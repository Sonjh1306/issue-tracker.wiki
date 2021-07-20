## 프롤로그
1. [iOS] GitHub을 제외한 Google, Naver, Kakao 로그인할 때 `http://www.sionn.net/api/login/{{social login}}/ios`로 아래의 JSON 데이터 보내주시면 회원가입처리(첫 접속만)후 JWT를 발행해드립니다.
```json
{
    "username": "BMO5",
    "email": "bmo5@gmail.com",
    "profile_image": "http://profile.url"
}
```

## GitHub

#### 로그인 화면 요청
- WEB : https://github.com/login/oauth/authorize?client_id=8f053229e25de08ed09d
- iOS : https://github.com/login/oauth/authorize?client_id=04fb3475fc652d5304a3

#### Redirect_URI
- WEB : http://www.sionn.net/login/github
- iOS : issueTracker://login

#### 로그인 요청 (JWT 발급)
- WEB : http://www.sionn.net/api/login/github/web?code={code}
- iOS : http://www.sionn.net/api/login/github/ios?code={code}

## Google

#### 로그인 화면 요청
- WEB : https://accounts.google.com/o/oauth2/v2/auth?client_id=195028719127-a5r87r9182sidvd6vjs9akod785k5t94.apps.googleusercontent.com&redirect_uri=http://www.sionn.net/login/google&response_type=code&scope=https://www.googleapis.com/auth/userinfo.email+https://www.googleapis.com/auth/userinfo.profile&flowName=GeneralOAuthFlow

#### Redirect_URI
- WEB : http://www.sionn.net/login/google

#### 로그인 요청(JWT 발급)
- WEB : http://www.sionn.net/api/login/google?code={code}
- iOS : http://www.sionn.net/api/login/google/ios

## Kakao

#### 로그인 화면 요청
- WEB : https://kauth.kakao.com/oauth/authorize?client_id=9e5543492002f4b2a2853b92861bb134&redirect_uri=http://www.sionn.net/login/kakao&response_type=code

#### Redirect_URI
- WEB : http://www.sionn.net/login/kakao

#### 로그인 요청(JWT 발급)
- WEB : http://www.sionn.net/api/login/kakao?code={code}
- iOS : http://www.sionn.net/api/login/kakao/ios

## Naver

#### 로그인 화면 요청
- WEB : https://nid.naver.com/oauth2.0/authorize?response_type=code&client_id=DhAPofnVzIKvhXOtMvY_&state=200&redirect_uri=http://www.sionn.net/login/naver

#### Redirect_URI
- WEB : http://www.sionn.net/login/naver

#### 로그인 요청(JWT 발급)
- WEB : http://www.sionn.net/api/login/naver?code={code}
- iOS : http://www.sionn.net/api/login/naver/ios