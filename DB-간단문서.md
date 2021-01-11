## user
* id : INT(11)
* email : VARCHAR(50)
* password : VARCHAR(200)
* nickname : VARCHAR(50)
* salt : VARCHAR(200)

## test
* id : INT(11)
* CategoryId : INT(11)
* UserId : INT(11)
* title : VARCHAR(50)
* description : VARCHAR(200)
* questionCount : INT(11)
* visitCount : INT(11)
* hidden : TINYINT(1)
* generated : TINYINT(1)
* finishCount : INT(11)

## question
* id : INT(11)
* TestId : INT(11)
* hint : VARCHAR(50)
* answer : VARCHAR(200)
* thumbnailUrl : VARCHAR(512)
* questionYoutubeUrl : VARCHAR(512)
* questionStartsFrom : INT(11)
* sound1Url : VARCHAR(512)
* sound3Url : VARCHAR(512)
* answerYoutubeUrl : VARCHAR(512)
* answerStartsFrom : INT(11)
* questionNumber : INT(11)

## category
* id : INT(11)
* thumbnailUrl : VARCHAR(512)
* description : VARCHAR(200)

## 기타사항
* 랜덤문구는 프론트에서 처리한다고 했으니 따로 반영 X