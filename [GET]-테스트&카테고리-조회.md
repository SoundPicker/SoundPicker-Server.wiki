## 전체 테스트
| METHOD  | PATH |
| :------ | :--: | 
|   GET   | /main | 

### 📌VIEW CAPTURE
<img width="300" src="https://user-images.githubusercontent.com/66619693/103538582-cd0d4200-4ed9-11eb-9a5d-c1bbcfc109c7.PNG">

### 📌RESPONSE BODY
```
{
    "status": 200,
    "success": true,
    "message": "Request 성공",
    "data": {
        "tests": [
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
                "id": 55,
                "title": "태연",
                "description": "태연 첫 솔로앨범",
                "questionCount": 1,
                "User": {
                    "nickname": "테스트유저"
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
        ],
        "categories": [
            {
                "id": 1,
                "thumbnailUrl": null,
                "description": "여아이돌"
            },
            {
                "id": 2,
                "thumbnailUrl": null,
                "description": "남아이돌"
            },
            {
                "id": 3,
                "thumbnailUrl": null,
                "description": "카테"
            },
            {
                "id": 4,
                "thumbnailUrl": null,
                "description": "고리"
            },
            {
                "id": 5,
                "thumbnailUrl": null,
                "description": "고리고리"
            }
        ]
    }
}
```