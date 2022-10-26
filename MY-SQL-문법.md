# 게시판 자동 넘버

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


## 댓글기능 SQL 설정
### 오라클 사용시
create table mp_reply (
    bno number not null,
    rno number not null,
    content varchar2(1000) not null,
    writer varchar2(50) not null,
    regdate date default sysdate,
    primary key(bno, rno)
);

alter table mp_reply add constraint mp_reply_bno foreign key(bno)
references mp_board(bno);

create sequence mp_reply_seq START WITH 1 MINVALUE 0;

commit;

###  MY-SQL 변경시











