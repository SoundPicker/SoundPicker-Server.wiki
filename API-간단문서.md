#### GET /main
: 메인화면의 여러 테스트들 / 카테고리들 조회
```js
// request : X

// response
{
  tests:[{test_id, title, description, questionCount, nickname}],
  categories:[{category_id, title}]
}

```

<br><br>


## test 관련 APIs

#### GET /test?category=카테고리아이디
: 해당 카테고리 아이디의 테스트 조회. 쿼리스트링 없으면 전체 테스트 조회.
```
// request : category_id

// response
[{test_id, title, description, questionCount, nickname}]
```

<br><br>
#### GET /test/:test_id
: 특정 테스트 정보 조회 (로딩화면시)
```js
// request : test_id

// response
[{questionNumber, sound1Url, sound3Url, hint, answer, thumbnailUrl, answerYoutubeUrl, answerStartsFrom}]
```


<br><br>
#### POST /test
: 테스트 만들기
```js
// request : token
{
  title,
  description,
  category_id,
  questions:[{questionNumber, questionYoutubeUrl, questionStartsFrom, hint, answer, thumbnail, answerYoutubeUrl, answerStartsFrom}]
}

// response : OK / Unauthorized / Error
```


<br><br>
#### PUT /test/:test_id
: 테스트 수정하기
```js
// request : token, test_id
{
  title,
  description,
  category_id,
  questions:[{questionNumber, questionYoutubeUrl, questionStartsFrom, hint, answer, thumbnail, answerYoutubeUrl, answerStartsFrom}]
}

// response : OK / Unauthorized / Error
```


<br><br>
#### DELETE /test/:test_id
: 테스트 삭제하기 -> hidden 토글하는 방식으로 서버에서 처리!
```js
// request : token, test_id
// response : OK / Unauthorized / Error
```


<br><br>
#### GET /test/recommendation
: 테스트 상위 6개 조회
```js
// request : X

// response
[{test_id, title, description, questionCount, nickname}]
```


<br><br><br><br>



## user 관련 APIs
#### POST /user/signup
: 회원가입
```js
// request
{email, password, nickname}

// response : OK / Error
```

<br><br>
#### POST /user/verify/email
: 이메일 중복확인
```js
// request
{email}

// response : OK / Already Exists / Error
```


<br><br>
#### POST /user/verify/nickname
: 닉네임 중복확인
```js
// request
{nickname}

// response : OK / Already Exists / Error
```


<br><br>
#### POST /user/signin
: 로그인
```js
// request
{email, password}

// response
{token, nickname}
```

<br><br>
#### PUT /user/logout
: 로그아웃
```js
// request : token
// response : OK / Error
```


<br><br>
#### GET /user/mypage
: 마이페이지 조회
```js
// request : token
// response
{email, nickname, tests:[test_id, title, description]}
```


<br><br>
#### PUT /user/email
: 유저 이메일 변경
```js
// request : token
{email}
// response : OK / Unauthorized / Already Exists / Error
```


<br><br>
#### PUT /user/nickname
: 유저 닉네임 변경
```js
// request : token
{nickname}
// response : OK / Unauthorized / Already Exists / Error
```


<br><br>
#### PUT /user/password
: 유저 비밀번호 변경
```js
// request : token
{password}
// response : OK / Unauthorized / Error
```