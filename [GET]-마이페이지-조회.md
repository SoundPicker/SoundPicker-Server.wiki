## 로그인
| METHOD  | PATH |
| :------ | :--: | 
|   GET   | /user/mypage | 
### 📌HEADERS
```
**Jwt**:eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MjEsImlhdCI6MTYwOTY5MzE4MywiZXhwIjoxNjEwNTU3MTgzLCJpc3MiOiJzb3VuZFBpY2tlciJ9.kH5Tat0t-uG-WjJpeuI6JmKNwFTzYPQxy_hFYCelW-g
```
{
    "status": 200,
    "success": true,
    "message": "마이페이지 조회 성공",
    "data": {
        "id": 21,
        "email": "test@email.com",
        "nickname": "테스트유저"
    }
}
### 📌REQUEST BODY
```
{
    "nickname":"테스트유저"
}
```
### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "마이페이지 조회 성공",
    "data": {
        "id": 21,
        "email": "test@email.com",
        "nickname": "테스트유저"
    }
}
```