## 로그인
| METHOD  | PATH |
| :------ | :--: | 
|   POST   | /user/signin | 

### 📌VIEW CAPTURE
<image width="500" src="https://user-images.githubusercontent.com/66619693/103509506-a41f8980-4ea6-11eb-84bf-1fc57e7c265b.PNG">

### 📌REQUEST BODY
```
{
    "email": "test@email.com",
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
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MjEsImlhdCI6MTYwOTY5MzE4MywiZXhwIjoxNjEwNTU3MTgzLCJpc3MiOiJzb3VuZFBpY2tlciJ9.kH5Tat0t-uG-WjJpeuI6JmKNwFTzYPQxy_hFYCelW-g",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MjEsImlhdCI6MTYwOTY5MzE4MywiZXhwIjoxNjExNTA3NTgzLCJpc3MiOiJzb3VuZFBpY2tlciJ9.rDDDh6jhhmdEX89PFWQh0WV90UJJKvIq2qQhQNwXZAs",
        "nickname": "테스트유저"
    }
}
```