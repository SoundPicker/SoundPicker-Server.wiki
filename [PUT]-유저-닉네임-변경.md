## 닉네임 변경
| METHOD  | PATH |
| :------ | :--: | 
|   PUT   | /user/nickname | 
### 📌HEADERS - jwt
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYwOTc2MTkyMCwiZXhwIjoxNjEwNjI1OTIwLCJpc3MiOiJzb3VuZFBpY2tlciJ9.xNOlbFSDFCzQOoYysxz-7yRhIcO_yyMpKY6uEjTPLTQ
```
### 📌REQUEST BODY
```
{
    "nickname": "사피엔스"
}
```
### 📌RESPONSE BODY
성공
```
{
    "status": 200,
    "success": true,
    "message": "닉네임 변경 성공",
    "data": {
        "id": 31,
        "nickname": "사피엔스"
    }
}
```
실패-already exists
```
{
    "status": 400,
    "success": false,
    "message": "이미 존재하는 닉네임 입니다."
}
```