### GET /main
: 메인화면의 여러 테스트들 / 카테고리들 조회
```js
// request : X

// response
{
  tests:[{test_id, title, description, questionCount, nickname}],
  categories:[{category_id, thumbnailUrl, title}]
}

```

## test 관련 APIs

### GET /test/:test_id
: 특정 테스트카드 클릭 시 로딩화면 때 불러올 데이터 조회
```js
// request : test_id

// response
[{questionNumber, sound1Url, sound3Url, hint, answer, thumbnailUrl, answerYoutubeUrl, answerStartsFrom}]
```

### POST /test
: 테스트 만들기
```js
// request : token
{
  title,
  description,
  questions:[{questionNumber, questionYoutubeUrl, questionStartsFrom, hint, answer, thumbnail, answerYoutubeUrl, answerStartsFrom}]
}

// response : OK / Error
```
### PUT /test/:test_id
: 테스트 수정하기
```js
// request : token, test_id
{
  title,
  description,
  questions:[{questionNumber, questionYoutubeUrl, questionStartsFrom, hint, answer, thumbnail, answerYoutubeUrl, answerStartsFrom}]
}

// response : OK / Error
```

### DELETE /test/:test_id
: 테스트 삭제하기
```js
// request : token, test_id
// response : OK / Error
```
<br><br><br>

## user 관련 APIs
### POST /user/signup
: 회원가입
```js
// request
{email, password, nickname}

// response : OK/Error
```

### POST /user/verify/nickname
: 닉네임 중복확인
```js
// request
{nickname}

// response : OK / Already Exists / Error
```
### POST /user/signin
: 로그인
```js
// request
{email, password}

// response
{token}
```
### GET /user/nickname
: 닉네임 조회
```js
// request
{token}

// response
{nickname}
```

### PUT /user/logout
: 로그아웃
```js
// request : token
// response : OK/error
```
### GET /user/mypage
: 마이페이지 조회
```
// request : token
// response
{email, nickname, tests:[title,description]}
```

### TODO
* 카테고리 소속 테스트 조회
* 이런 테스트는 어떠세요?
