## 비밀번호 변경
| METHOD  | PATH |
| :------ | :--: | 
|   PUT   | /user/password | 
### 📌HEADERS - jwt
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYwOTc2MTkyMCwiZXhwIjoxNjEwNjI1OTIwLCJpc3MiOiJzb3VuZFBpY2tlciJ9.xNOlbFSDFCzQOoYysxz-7yRhIcO_yyMpKY6uEjTPLTQ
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