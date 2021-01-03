## 닉네임 변경
| METHOD  | PATH |
| :------ | :--: | 
|   PUT   | /user/nickname | 
### 📌HEADERS - jwt
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MjEsImlhdCI6MTYwOTY5MzE4MywiZXhwIjoxNjEwNTU3MTgzLCJpc3MiOiJzb3VuZFBpY2tlciJ9.kH5Tat0t-uG-WjJpeuI6JmKNwFTzYPQxy_hFYCelW-g
```
### 📌REQUEST BODY
```
{
    "nickname": "테스트유저_바꿈"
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
        "id": 21,
        "nickname": "테스트유저_바꿈"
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