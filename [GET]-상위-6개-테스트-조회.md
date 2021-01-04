## 상위 6개 테스트 조회
| METHOD  | PATH |
| :------ | :--: | 
|   GET   | /test/recommendation | 

### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "테스트 목록 조회 성공",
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
        },
        {
            "id": 72,
            "title": "레드벨벳 띵곡잔치",
            "description": "레벨레벨 수정",
            "questionCount": 3,
            "User": {
                "nickname": "사피엔스"
            }
        },
        {
            "id": 55,
            "title": "태연",
            "description": "태연 첫 솔로앨범",
            "questionCount": 1,
            "User": {
                "nickname": "테스트유저"
            }
        },
        {
            "id": 65,
            "title": "샘플테스트",
            "description": "샘플테스트설명설명",
            "questionCount": 3,
            "User": {
                "nickname": "나는aa다"
            }
        },
        {
            "id": 66,
            "title": "문제수정테스트",
            "description": "바뀌어라얍",
            "questionCount": 3,
            "User": {
                "nickname": "나는aa다"
            }
        }
    ]
}
```