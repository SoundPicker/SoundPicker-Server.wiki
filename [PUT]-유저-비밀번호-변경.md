## 비밀번호 변경
| METHOD  | PATH |
| :------ | :--: | 
|   PUT   | /user/password | 
### 📌HEADERS - jwt
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYxMDAxNjg5MywiZXhwIjoxNjEwODgwODkzLCJpc3MiOiJzb3VuZFBpY2tlciJ9.ZyqJ7YaccSGGimwwxBn9XGRfwJlItw5DmlI0VSoYhTA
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