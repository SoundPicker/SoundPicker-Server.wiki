## 상위 6개 테스트 조회
| METHOD  | PATH |
| :------ | :--: | 
|   GET   | /test/recommendation | 

### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "Request 성공",
    "data": [
        {
            "id": 2,
            "title": "레드벨벳수정",
            "description": "수정수정",
            "questionCount": 3,
            "User": {
                "nickname": "하트"
            }
        },
        {
            "id": 3,
            "title": "두유노BTS?",
            "description": "아미아미",
            "questionCount": 9,
            "User": {
                "nickname": "하트"
            }
        }
    ]
}
```