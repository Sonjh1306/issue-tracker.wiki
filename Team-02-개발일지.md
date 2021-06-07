# 개발일지

## 팀원
|`BE`|`iOS`|`FE`|
|---|---|---|
|Shion|Aiden|Sienna
|Yeon|BMO|

## 2021-05-02(월)

## 공통
- Ground Rule 정하기(커밋 규칙, 브랜치 관리, 회의 횟수 및 시간)
- 기본적인 JSON format 구성 관련하여 회의 진행

----


## 2021-05-03(화)

## 🤖Back-End 
- Entity 구현
- DB 설계 및 스키마 생성

### **Discussed Issue**
- 테이블간 relationship에 대해서 추가 여부 논의


## 🐭iOS
- 게임 목록 화면 UI 
- 게임 진행 화면 UI

### **Discussed Issue**
- 화면 구성할 경우 구성을 어떻게 해야 하는지에 대해서 서로 논의를 많이함.
- 코드스쿼드 공간에서 같이 대화를 통해 페어 프로그래밍을 하면서 진행함.
----

## 2021-05-05(수)

## 🤖Back-End 
### 휴식

## 🐭iOS
### 휴식
----

## 2021-05-06(목)

## 🤖Back-End 
- DTO, Repository, Service, Controller 생성
- Game Entity에서 @Embedded 사용 & 그 외 enum
- 또 뭐 있나?

### **Discussed Issue**
- DTO에 대해서 생각을 나눔
- 깃헙 이슈에 대한거


## 🐭iOS
- 스코어 화면 UI 
- 네트워크

### **Discussed Issue**
- 상세 스코어 화면에서 StackView 사용 여부 논의
- 네트워크 시 Combine 사용 여부 논의 및 네트워크 DTO, Entity 구조 논의
----

## 2021-05-07(금)

## 🤖Back-End 
- Mock API 배포를 위한 열렬한 투지 성공했으나 새벽2시반!!!😱😱
- 대신 MOCK이 아닌 API로 성공(?)
- 내일 중으로 될듯..(?)

### **Discussed Issue**
- Mock API 로직없이 껍데기만 만들기로
- iOS와 같이 README 어덯게 작성할지. iOS팀이 다했지만~!

## 🐭iOS
- 

### **Discussed Issue**
- 

---
## 2021-05-08(토)

## 🤖Back-End 
### Kyu
- 8080포트로 일단 배포완료 / 배포요구사항 월욜아침에 하도록 하겠음
- [discuss 하고싶은 사항](https://github.com/kyu-kim-kr/baseball/issues/16)
- [코드 업데이트 되어야할 사항](https://github.com/kyu-kim-kr/baseball/issues/15)

### **Discussed Issue**
- 

## 🐭iOS
- 

### **Discussed Issue**
- 

---
## 2021-05-10(월)

## 🤖Back-End 
- 서로 같은 코드인데 런타임 에러 발생 해결 (대소문자 문제) w/ Dr. Pyro, Dr. Robin
- 그에 따른 문제 접근 방법 & 파이로가 소개해준 웹 디비 도구 (mysql, oracle 등 간단히 접속 가능) & [docker 셋팅](https://github.com/ghojeong/baseball/tree/be/be)
- SBO/Player 에 따른 로직 처리 (연관 PR/Issue: [#17](https://github.com/kyu-kim-kr/baseball/pull/17) [#19](https://github.com/kyu-kim-kr/baseball/issues/19))

## 🐭iOS
- 

### **Discussed Issue**
- 

---
## 2021-05-11(화)

## 🤖Back-End 
- [iOS 요청사항 (게임 List)](https://github.com/kyu-kim-kr/baseball/issues/18)
- [[kyu/ballcount] BallCount 생성 못하는 문제 해결](https://github.com/kyu-kim-kr/baseball/issues/21)
- [[kyu/ballcount] Sbo 랜덤으로 가져오기](https://github.com/kyu-kim-kr/baseball/issues/22)
- [API 중간 현황](https://github.com/kyu-kim-kr/baseball/issues/26)
- [Feature : Game Score 로직 구현 (2차 수정)](https://github.com/kyu-kim-kr/baseball/pull/20)
- [Sbo 응답 문제 해결중 by Tree](https://github.com/kyu-kim-kr/baseball/issues/27)

## 🐭iOS
- 

### **Discussed Issue**
- 
---
## 2021-05-12(수)

## 🤖Back-End 
- 모든 API 완료
  * [점수, 초/말 문제](https://github.com/kyu-kim-kr/baseball/issues/29)
  * [Sbo 응답 문제 해결](https://github.com/kyu-kim-kr/baseball/issues/27)
  * 기타 여러가지 문제들 해결
![2021-05-13_07-56-42](https://user-images.githubusercontent.com/59721293/118036556-d09d6200-b3c0-11eb-910e-8c90f6d9497f.jpg)
![2021-05-13_07-57-26](https://user-images.githubusercontent.com/59721293/118036594-deeb7e00-b3c0-11eb-9b18-335ab2e47891.jpg)

- [요구사항에 따른 서버 배포 완료](https://github.com/kyu-kim-kr/baseball/issues/10)

## 🐭iOS
- 

### **Discussed Issue**
- 

---
## 2021-05-13(목)

## 🤖Back-End 
- 트리와의 즐거운 톡톡
- 선수 데이터 삽입

<img src="https://images.velog.io/images/kyukim/post/afa9fd92-c9b6-4b56-8434-7c4a10dc9b1d/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202021-05-13%20%EC%98%A4%ED%9B%84%202.34.20.png" width=500>

<img src="https://images.velog.io/images/kyukim/post/0fe66a76-dfda-4c99-845a-b25c3ad54b3c/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202021-05-13%20%EC%98%A4%ED%9B%84%202.54.38.png" width=500>

<img src="https://images.velog.io/images/kyukim/post/db3c2e8a-4984-45e8-9d01-74f867302d76/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202021-05-13%20%EC%98%A4%ED%9B%84%202.54.48.png" width=500>

## 🐭iOS
- 

### **Discussed Issue**
- 