## 비밀번호 변경
| METHOD  | PATH |
| :------ | :--: | 
|   PUT   | /user/password | 
### 📌HEADERS - jwt
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYxMDAxNzMwMiwiZXhwIjoxNjEwODgxMzAyLCJpc3MiOiJzb3VuZFBpY2tlciJ9.TIpgrP2-_a-ZMroP7s-7-v3hngiiZ3RnO7z-tTLNhC0
```
### 📌REQUEST BODY
```
{
    "password": "123456"
}
```
### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "비밀번호 변경 성공 "
}
```