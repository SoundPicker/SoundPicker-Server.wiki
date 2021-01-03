## 비밀번호 변경
| METHOD  | PATH |
| :------ | :--: | 
|   PUT   | /user/password | 
### 📌HEADERS
```
JWT:
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MjEsImlhdCI6MTYwOTY5MzE4MywiZXhwIjoxNjEwNTU3MTgzLCJpc3MiOiJzb3VuZFBpY2tlciJ9.kH5Tat0t-uG-WjJpeuI6JmKNwFTzYPQxy_hFYCelW-g
```
### 📌REQUEST BODY
```
{
    "password": "123456"
}
```
### 📌RESPONSE BODY
성공
```
{
    "status": 200,
    "success": true,
    "message": "비밀번호 변경 성공 "
}
```