## OAuth 
- 깃허브
- 애플
- 구글
- 카카오
- 네이버

## DB
- issue
    - id
    - title
    - label
    - milestone
    - created_time
    - is_open
     
- lable 
    - id
    - title
    - content
    - color
    
- content
    - id
    - content
    - file
    - created_time
    
- milestone
    - id
    - title
    - content
    - created_date
    - due_date
    - is_open
    
- user
    - id
    - username
    - email
    - password
    - oauth_resource
    - profile_image

## API

### 회원
- 회원가입
- 로그인
- 로그아웃

### 이슈 
- 생성
- 수정
- 삭제 
- 검색 (filtering)
- 조회 
    - 전체조회 
    - 코멘트 포함해서 하나의 issue조회 

### 레이블
- 생성
- 수정
- 삭제
- 조회
    - 전체조회

### 마일스톤
- 생성
- 수정
- 삭제
- 조회
    - 전체조회


### 코멘트
- 생성
- 수정
- 삭제
- 조회
    - 이슈에 달린 코멘트 조회

## FE, iOS와 상의할 부분
- 이슈, 코멘트 api 따로 제공? or 한번에 필요한 모든 데이터 제공? 
- 마일스톤 상태바를 위해 api 어떻게 제공?
  - 퍼센트로? or 전체 이슈 개수와 open된 이슈 개수 



## 배포 진행
- 배포 먼저 하고 기능 구현할때마다 배포
- GitHub action 배포 자동화는 차차 적용 

## 스토리
- 사용자 입장에서 애플리케이션을 사용했을 때의 경험을 글로 적어본다.

