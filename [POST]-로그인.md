## 로그인
| METHOD  | PATH |
| :------ | :--: | 
|   POST   | /user/signin | 

### 📌VIEW CAPTURE
<img width="500" src="https://user-images.githubusercontent.com/66619693/103510357-720f2700-4ea8-11eb-9aa1-a89739821d93.PNG">

### 📌REQUEST BODY
```
{
    "email": "soundpicker@email.com",
    "password": "1234"
}
```
### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYwOTc2MTkyMCwiZXhwIjoxNjEwNjI1OTIwLCJpc3MiOiJzb3VuZFBpY2tlciJ9.xNOlbFSDFCzQOoYysxz-7yRhIcO_yyMpKY6uEjTPLTQ",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYwOTc2MTkyMCwiZXhwIjoxNjExNTc2MzIwLCJpc3MiOiJzb3VuZFBpY2tlciJ9.sIbTM5f043qVeNSC6CV0MMEoSZ_wOLjqIClsd3hAQS0",
        "nickname": "사픽"
    }
}
```