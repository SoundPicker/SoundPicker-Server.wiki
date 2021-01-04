## 마이페이지
| METHOD  | PATH |
| :------ | :--: | 
|   GET   | /user/mypage | 

### 📌VIEW CAPTURE
<img width="500" src="https://user-images.githubusercontent.com/66619693/103510543-cd411980-4ea8-11eb-83eb-15a10f24f9c1.PNG">

### 📌HEADERS -jwt
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MzEsImlhdCI6MTYwOTc2MTkyMCwiZXhwIjoxNjEwNjI1OTIwLCJpc3MiOiJzb3VuZFBpY2tlciJ9.xNOlbFSDFCzQOoYysxz-7yRhIcO_yyMpKY6uEjTPLTQ
```
### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "마이페이지 조회 성공",
    "data": {
        "id": 31,
        "email": "sapiens@email.com",
        "nickname": "사피엔스",
        "Tests": [
            {
                "id": 72,
                "title": "레드벨벳 띵곡잔치",
                "description": "레벨레벨 수정",
                "generated": 1
            }
        ]
    }
}
```