## Architecture
- DevelopmentOperations  
![MenMeet WEB SERVICE](https://user-images.githubusercontent.com/79188190/200056473-1dae436d-5cfe-4341-865f-cfbb7b0a1706.png)

- DataBase ERD  
![KakaoTalk_20221105_041332785](https://user-images.githubusercontent.com/79188190/200056939-de43b9eb-d96c-4516-b48c-8f5355a9beda.jpg)


- ClassDiagram  
![menmeet백엔드 클래스 다이어그램](https://user-images.githubusercontent.com/79188190/200056615-09f530d1-dd55-471c-a23c-fae4c3de383f.png)

프로시저 코드   
`
CREATE DEFINER=`mentoss`@`%` PROCEDURE `MenMeetDatabase`.`showPostList`(IN _category INT, IN _isMentor INT, IN _keyword VARCHAR(20), IN _pageNum INT)
BEGIN
	DECLARE pageCounter INT ;
	SET pageCounter = (_pageNum - 1) * 10;
	SELECT * FROM mentoring_post mp 
	WHERE  IF (_category IS NULL, mp.category IS NOT NULL , mp.category = _category)
	AND IF (_isMentor IS NULL, mp.mentoring_target IS NOT NULL, mp.mentoring_target = _isMentor)
	AND IF (_keyword IS NULL, mp.title IS NOT NULL, mp.title LIKE CONCAT('%',_keyword,'%')OR  mp.content LIKE CONCAT('%',_keyword,'%'))
	ORDER BY mp.post_num  DESC 
	LIMIT pageCounter, 10
	;
END
`
   
## Skill & Spec & Tool 
- React
- SpringBoot - Java11  
- JPA - Hibernate  
- AWS EC2 - UbuntuOs  
- AWS RDS - MariaDB  
- ETC Tool  
JIRA (협업 관리 도구)  
PostMan (HTTP 동작 확인)  
MobaXterm (AWS EC2 console 접근)  
DBeaver (AWS RDS 접근)  

