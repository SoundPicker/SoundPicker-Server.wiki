## 이메일 변경
| METHOD  | PATH |
| :------ | :--: | 
|   PUT   | /user/email | 
### 📌HEADERS - jwt
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MjEsImlhdCI6MTYwOTY5MzE4MywiZXhwIjoxNjEwNTU3MTgzLCJpc3MiOiJzb3VuZFBpY2tlciJ9.kH5Tat0t-uG-WjJpeuI6JmKNwFTzYPQxy_hFYCelW-g
```
### 📌REQUEST BODY
```
{
    "email": "test_changed@email.com"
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
        "id": 21,
        "email": "test_changed@email.com"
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