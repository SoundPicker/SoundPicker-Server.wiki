## 이메일 변경
| METHOD  | PATH |
| :------ | :--: | 
|   PUT   | /user/email | 
### 📌HEADERS - jwt
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYxMDAxNzMwMiwiZXhwIjoxNjEwODgxMzAyLCJpc3MiOiJzb3VuZFBpY2tlciJ9.TIpgrP2-_a-ZMroP7s-7-v3hngiiZ3RnO7z-tTLNhC0
```
### 📌REQUEST BODY
```
{
    "email": "sapiens@email.com"
}
```
### 📌RESPONSE BODY
성공
```
{
    "status": 200,
    "success": true,
    "message": "이메일 변경 성공",
    "data": {
        "id": 31,
        "email": "sapiens@email.com"
    }
}
```
실패-already exists
```
{
    "status": 400,
    "success": false,
    "message": "이미 존재하는 이메일 입니다."
}
```