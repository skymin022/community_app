# community_app
주제 : 간단한 커뮤니티 앱 MVP 개발

## 주요기능 
1. 회원가입/로그인
2. 글(목록/상세/작성/수정)
3. 이미지 첨부, 댓글 

## 사용 기술 
- Frontend : React Native
- Backend : spring boot, MyBatis, PageHelper, Lombok, jwt 
- Backend - 구조 : controller, domain, service(service, serviceImpl), mapper , util, config 
- DB : MySQL
- 이미지 Firebase 
- 테스트 : android emulator 



### 실행 절차
1. npx @react-native-community/cli init MyCommunityApp
2. 해당 프로젝트로 이동후 npm install
3. npx react-native start
4. npx react-native run-android
5. npx react-native run-android
6. npx react-native log-android