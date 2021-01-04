## 마이페이지
| METHOD  | PATH |
| :------ | :--: | 
|   GET   | /user/mypage | 

### 📌VIEW CAPTURE
<img width="500" src="https://user-images.githubusercontent.com/66619693/103510543-cd411980-4ea8-11eb-83eb-15a10f24f9c1.PNG">

### 📌HEADERS -jwt
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MjEsImlhdCI6MTYwOTY5MzE4MywiZXhwIjoxNjEwNTU3MTgzLCJpc3MiOiJzb3VuZFBpY2tlciJ9.kH5Tat0t-uG-WjJpeuI6JmKNwFTzYPQxy_hFYCelW-g
```
### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "마이페이지 조회 성공",
    "data": {
        "id": 21,
        "email": "test_changed@email.com",
        "nickname": "테스트유저_바꿈",
        "Tests": [
            {
                "id": 54,
                "title": "태연수정테스트",
                "description": "바뀌어라얍"
            }
        ]
    }
}
```