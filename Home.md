Welcome to the SoundPicker-Server wiki!

#### DB 간단문서 : [링크](https://github.com/SoundPicker/SoundPicker-Server/wiki/DB-%EA%B0%84%EB%8B%A8%EB%AC%B8%EC%84%9C)
#### API 간단문서 : [링크](https://github.com/SoundPicker/SoundPicker-Server/wiki/API-%EA%B0%84%EB%8B%A8%EB%AC%B8%EC%84%9C)
#
# 📃API 명세서📃
## 📌BASE URI: 3.35.187.65:3000/
### ⚡Main
| Method | Route | Info |
|--------|-------|------|
|  GET   | /main/|[테스트&카테고리 조회](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BGET%5D-%ED%85%8C%EC%8A%A4%ED%8A%B8&%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EC%A1%B0%ED%9A%8C)|

### ⚡Test - [준우](https://github.com/KangJunewoo)
| Method | Route | Info |
|--------|-------|------|
|  GET   | /test/|[전체 테스트 조회](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BGET%5D-%EC%A0%84%EC%B2%B4-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)|
|  GET   | /test/:TestId | [특정 테스트 조회](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BGET%5D-%ED%8A%B9%EC%A0%95-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C) |
|  GET   | /test/:TestId/updatepage | [특정 테스트 조회 - 수정페이지](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BGET%5D-%ED%8A%B9%EC%A0%95-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C---%EC%88%98%EC%A0%95%ED%8E%98%EC%9D%B4%EC%A7%80%EC%9A%A9) |
|  GET   | /test/recommendation |[상위 6개 테스트 조회](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BGET%5D-%EC%83%81%EC%9C%84-6%EA%B0%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C)|
|  POST  | /test/|[테스트&문제 생성](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BPOST%5D-%ED%85%8C%EC%8A%A4%ED%8A%B8&%EB%AC%B8%EC%A0%9C-%EC%83%9D%EC%84%B1)|
|  PUT   | /test/:TestId|[테스트&문제 수정](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BPUT%5D-%ED%85%8C%EC%8A%A4%ED%8A%B8&%EB%AC%B8%EC%A0%9C-%EC%88%98%EC%A0%95)|
|  DEL   | /test/:TestId|[테스트 숨기기](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BDEL%5D-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%88%A8%EA%B8%B0%EA%B8%B0)|

### ⚡User - [혜림](https://github.com/herimhong)
| Method | Route | Info |
|--------|-------|------|
|  POST   | /user/signup|[회원가입](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BPOST%5D-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)|
|  POST  | /user/verify/email | [이메일 중복확인](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BPOST%5D-%EC%9D%B4%EB%A9%94%EC%9D%BC-%EC%A4%91%EB%B3%B5%ED%99%95%EC%9D%B8) |
|  POST   | /user/verify/nickname |[닉네임 중복확인](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BPOST%5D-%EB%8B%89%EB%84%A4%EC%9E%84-%EC%A4%91%EB%B3%B5%ED%99%95%EC%9D%B8)|
|  POST   | /user/signin|[로그인](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BPOST%5D-%EB%A1%9C%EA%B7%B8%EC%9D%B8)| [혜림](https://github.com/herimhong)|
|  GET   | /user/mypage|[마이페이지 조회](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BGET%5D-%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%A1%B0%ED%9A%8C)|
|  PUT   | /user/email|[유저 이메일 변경](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BPUT%5D-%EC%9C%A0%EC%A0%80-%EC%9D%B4%EB%A9%94%EC%9D%BC-%EB%B3%80%EA%B2%BD)|
|  PUT   | /user/nickname|[유저 닉네임 변경](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BPUT%5D-%EC%9C%A0%EC%A0%80-%EB%8B%89%EB%84%A4%EC%9E%84-%EB%B3%80%EA%B2%BD)|
|  PUT   | /user/password|[유저 비밀번호 변경](https://github.com/SoundPicker/SoundPicker-Server/wiki/%5BPUT%5D-%EC%9C%A0%EC%A0%80-%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EB%B3%80%EA%B2%BD)|

#
### ✔API 구현 진행상황: 1차 완성 완료