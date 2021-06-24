## 프롤로그
1. iOS와의 연동은 더 학습해보고 하루 속히 진행하겠습니다...🥲
2. 프론트엔드 배포시 로그인 화면 요청 URI 및 Redirect_URI가 변동될 수 있습니다. (http://localhost:3000 -> http://54.180.163.2)

## GitHub

#### 로그인 화면 요청
- WEB : https://github.com/login/oauth/authorize?client_id=8f053229e25de08ed09d
- iOS : https://github.com/login/oauth/authorize?client_id=04fb3475fc652d5304a3

#### Redirect_URI
- WEB : http://localhost:3000/login/github
- iOS : issueTracker://login

#### 로그인 요청 (JWT 발급)
- WEB : http://54.180.163.2/api/login/github/web?code={code}
- iOS : http://54.180.163.2/api/login/github/ios?code={code}

## Google

#### 로그인 화면 요청
- WEB : https://accounts.google.com/o/oauth2/v2/auth?client_id=195028719127-a5r87r9182sidvd6vjs9akod785k5t94.apps.googleusercontent.com&redirect_uri=http://localhost:3000/login/google&response_type=code&scope=https://www.googleapis.com/auth/userinfo.email+https://www.googleapis.com/auth/userinfo.profile&flowName=GeneralOAuthFlow
- iOS : 

#### Redirect_URI
- WEB : http://localhost:3000/login/google
- iOS : 

#### 로그인 요청(JWT 발급)
- WEB : http://54.180.163.2/api/login/google?code={code}
- iOS : 

## Kakao

#### 로그인 화면 요청
- WEB : https://kauth.kakao.com/oauth/authorize?client_id=9e5543492002f4b2a2853b92861bb134&redirect_uri=http://localhost:3000/login/kakao&response_type=code

#### Redirect_URI
- WEB : http://localhost:3000/login/kakao
- iOS : 

#### 로그인 요청(JWT 발급)
- WEB : http://54.180.163.2/api/login/kakao?code={code}
- iOS : 

## Naver

#### 로그인 화면 요청
- WEB : https://nid.naver.com/oauth2.0/authorize?response_type=code&client_id=DhAPofnVzIKvhXOtMvY_&state=200&redirect_uri=http://localhost:3000/login/naver

#### Redirect_URI
- WEB : http://localhost:3000/login/naver
- iOS : 

#### 로그인 요청(JWT 발급)
- WEB : http://54.180.163.2/api/login/naver?code={code}
- iOS : 