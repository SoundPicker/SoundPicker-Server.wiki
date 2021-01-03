## 닉네임 중복확인
| METHOD  | PATH |
| :------ | :--: | 
|   POST   | /user/verify/nickname | 

### 📌REQUEST BODY
```
{
    "nickname": "테스트유저"
}
```
### 📌RESPONSE BODY
```
{
    "status": 400,
    "success": false,
    "message": "이미 존재하는 닉네임 입니다."
}
```