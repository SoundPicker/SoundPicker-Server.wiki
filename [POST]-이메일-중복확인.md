## 이메일 중복확인
| METHOD  | PATH |
| :------ | :--: | 
|   POST   | /user/verify/email | 

### 📌REQUEST BODY
```
{
    "email": "soundpicker@email.com"
}
```
### 📌RESPONSE BODY
```
{
    "status": 400,
    "success": false,
    "message": "이미 존재하는 이메일 입니다."
}
```