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
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYxMDAxNjg5MywiZXhwIjoxNjEwODgwODkzLCJpc3MiOiJzb3VuZFBpY2tlciJ9.ZyqJ7YaccSGGimwwxBn9XGRfwJlItw5DmlI0VSoYhTA",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYxMDAxNjg5MywiZXhwIjoxNjExODMxMjkzLCJpc3MiOiJzb3VuZFBpY2tlciJ9.WGPMOI8NfMWZ2g-XjUuxtbVgqiAii_bNfJqjYIh-dJo",
        "nickname": "사픽"
    }
}
```