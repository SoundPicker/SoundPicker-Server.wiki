## 로그인
| METHOD  | PATH |
| :------ | :--: | 
|   POST   | /user/signin | 

### 📌VIEW
<img width="500" src="https://user-images.githubusercontent.com/66619693/103510357-720f2700-4ea8-11eb-9aa1-a89739821d93.PNG">

### 📌REQUEST BODY
```
{
    "email": "soundpicker@email.com",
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
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYxMDAxNzMwMiwiZXhwIjoxNjEwODgxMzAyLCJpc3MiOiJzb3VuZFBpY2tlciJ9.TIpgrP2-_a-ZMroP7s-7-v3hngiiZ3RnO7z-tTLNhC0",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYxMDAxNzMwMiwiZXhwIjoxNjExODMxNzAyLCJpc3MiOiJzb3VuZFBpY2tlciJ9.It_zCvZpXnuEKjSik0kfbYyB_puKHQqKASl24TLoZRE",
        "nickname": "사픽"
    }
}
```