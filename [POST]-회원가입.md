## 회원가입
| METHOD  | PATH |
| :------ | :--: | 
|   POST   | /user/signup | 

### 📌VIEW CAPTURE
<img width="500" src="https://user-images.githubusercontent.com/66619693/103509506-a41f8980-4ea6-11eb-84bf-1fc57e7c265b.PNG">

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