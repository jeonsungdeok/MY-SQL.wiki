## 게시판 자동 넘버

### 게시판 자동으로 넘버값 지정 방법
*  BNO INT NOT NULL AUTO_INCREMENT

* 사용 XML에서는 BNO 의 설정을 안한다 자동으로 들어가기 때문



<details>
<summary>MY SQL 쿼리 생성 방법</summary>
<div markdown="1">



CREATE TABLE MP_BOARD(
BNO INT NOT NULL AUTO_INCREMENT,
TITLE VARCHAR(100)     NOT NULL,
CONTENT VARCHAR(2000)  NOT NULL,
WRITER VARCHAR(100)    NOT NULL,
REGDATE DATETIME DEFAULT CURRENT_TIMESTAMP,
PRIMARY KEY(BNO)
);


### xml
   <insert id="insert">
	   INSERT INTO MP_BOARD(    
	   					       TITLE 
	   					      , CONTENT 
	   					      , WRITER  )
	                 VALUES(   
	                 		  	 #{title}
	                 		  , #{content}
	                 		  , #{writer}  )
   
   </insert>

</div>
</details>



<br/>


## Like 검색 처리 방법

* 오라클 쿼리

* 문자열을 합칠 때 || 대신 

<details>
<summary>MyBatis Like 검색 처리</summary>
<div markdown="1">

[MySQL]    title like CONCAT('%',#{keyword},'%')
<br/>

[Oracle]   title like '%' ||  #{keyword} || '%'
<br/>

[MSSQL]    title like '%' + #{keyword} + '%'
<br/>


</div>
</details>

<br/>

## $ 인식 불가
* jsp파일 맨위에 jquery를 불러오는 소스를 추가

<details>
<summary> jquery를 불러오는 소스 추가</summary>
<div markdown="1">




<br/>



<!-- jquery를 불러옵니다. jquery.com download 페이지를 참조해주세요 -->
<script src="//code.jquery.com/jquery-1.11.3.min.js"></script>
<script src="//code.jquery.com/jquery-migrate-1.2.1.min.js"></script>

<br/>

<script>
window.onload = function(){
//전체주소
console.log("url : "+$(location).attr('href'));

<br/>
//http:, localhost:port번호, index.html ?test=tttt 순으로 나누어져 있습니다.
console.log("url : "+$(location).attr('protocol')+"//"+$(location).attr('host')+""+$(location).attr('pathname')+""+$(location).attr('search'));
}
</script>

<br/>

</div>
</details>












