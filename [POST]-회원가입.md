## 회원가입
| METHOD  | PATH |
| :------ | :--: | 
|   POST   | /user/signup | 

### 📌VIEW CAPTURE

### 📌REQUEST BODY
```
{
    "email": "test@email.com",
    "password": "1234",
    "nickname": "테스트유저"
}
```
### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "회원가입성공",
    "data": {
        "email": "test@email.com",
        "password": "X7tY5bZJN83cvoxGnSf0KC4OjCItZym5ChXwO6n+LeSdDWnLYYSkxvuzbtfrNeq631ArgZq84D/7a8jCb8HnUg==",
        "nickname": "테스트유저"
    }
}
```