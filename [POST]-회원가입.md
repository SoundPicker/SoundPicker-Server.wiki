## 회원가입
| METHOD  | PATH |
| :------ | :--: | 
|   POST   | /user/signup | 

### 📌VIEW CAPTURE
<img width="500" src="https://user-images.githubusercontent.com/66619693/103509506-a41f8980-4ea6-11eb-84bf-1fc57e7c265b.PNG">

### 📌REQUEST BODY
```
{
    "email": "soundpicker@email.com",
    "password": "1234",
    "nickname": "사픽"
}
```
### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "회원가입성공",
    "data": {
        "email": "soundpicker@email.com",
        "nickname": "사픽"
    }
}
```