## [이번에 Node.js 공부하면서 몽고디비가 필요하였다.](https://parkdoyoung98.tistory.com/43)



그러면서 몽고디비를 셋팅하려고하는데 ····. 



잡다한 글은 일상에 하고, 바로 본론부터 해보자.





몽고 디비 페이지를 접속해주세요.


1. [MongoDB](https://www.mongodb.com/cloud/atlas/lp/try4?utm_content=rlsavisitor&utm_source=google&utm_campaign=search_gs_pl_evergreen_atlas_core_retarget-brand_gic-null_apac-all_ps-all_desktop_eng_lead&utm_term=mongodb%20atlas&utm_medium=cpc_paid_search&utm_ad=e&utm_ad_campaign_id=14412646476&adgroup=131761130772&cq_cmp=14412646476&gclid=Cj0KCQjwn9CgBhDjARIsAD15h0DN9WeoSZq1XNAtFONqKJvX683lkIiIfKGk4A28d98wFfH92uHgRgcaAga7EALw_wcB)
2. [MongoDB2](https://www.mongodb.com/)

※ 사실 별 차이는 없음 본인 편한곳으로 ····

![20230318_142905](https://user-images.githubusercontent.com/110442250/226087919-efa2a88d-ed04-4498-b09a-6c45d9accc2c.jpg)


나중에 변경 가능하니 잘 채워 넣어 봅시다.


![20230318_142927](https://user-images.githubusercontent.com/110442250/226087939-a1123fa5-acc3-49e2-ae1a-9db8765c7016.jpg)



무료 티어 및 서버 위치 한국과 물리적으로 가장 가까운 곳을 골라줍니다.


![20230318_143036](https://user-images.githubusercontent.com/110442250/226087945-7f04b944-97f1-40ab-9b5c-9cbfac84e5b1.jpg)




Database Access 메뉴에서 DB 접속용 아이디/비번을 생성합니다.


![20230318_143139](https://user-images.githubusercontent.com/110442250/226087952-f869266e-3e83-4c01-9cf6-a233f8d248e2.jpg)



아주 안전해보이는 admin/qwer1234 이런 아이디 비번은 어떨까요 _**아무튼 만들고 잘 기억해두십시오.**_

![20230318_143223](https://user-images.githubusercontent.com/110442250/226087972-69be03ec-bce4-42d4-8a19-ed34bc6696b5.jpg)



▲ 주의점은 역할을 atlas admin으로 설정합시다.

그래야 그 아이디로 nodejs에서 DB 접속가능


Network Access 메뉴에서 IP를 추가합니다.


스타벅스에서 코딩? Allow access from anywhere을 누르시거나 0.0.0.0/0 을 추가합니다. 

![20230318_143423](https://user-images.githubusercontent.com/110442250/226088005-709d33e7-61fe-49e0-8456-8334a36892a6.jpg)


Database / collection 만들기를 진행합니다.



Cluster는 하나의 호스팅 공간,



거기 안에 데이터베이스를 만들어야 데이터를 저장할 수 있습니다. 


![20230318_143453](https://user-images.githubusercontent.com/110442250/226088016-32e72cd5-65f0-4c35-8fa9-c567bc4f67f9.jpg)

![20230318_143508](https://user-images.githubusercontent.com/110442250/226088021-5eae0822-1016-4bcd-93f8-40fc8cbc7394.jpg)
![20230318_143614](https://user-images.githubusercontent.com/110442250/226088026-57908483-6ece-4751-bff5-62c30512d3c7.jpg)



▲ 데이터베이스 이름을 맘대로 설정해주면 됩니다.

저는 이렇게 했는데 이러면 mongonodeapp이라는 이름의 데이터베이스가 하나 생성됩니다. 






## 여기서 잠깐!



### Mongo DB 사용이유는?



- 처음 다룰 때 어려운 셋팅작업이 필요하지 않음 (스키마 생성 등 필요없음)

- SQL 안배워도 됨

- 복잡한 자료형 몰라도 됨

- 평생 무료 호스팅해주는 곳이 있음 

.

.

.



## DB 접속하는 URL 찾아오기


1. 메인화면 셋팅이 끝나면 CONNECT라는 작은 흰색 버튼 누르기

2. 가운데 Connect Your Application 버튼 누르기

3. (1) Choose your driver version 에서 Node.js 선택되어있는지 잘 확인하기

3. (2) 밑에 접속 URL(Connection String) 긴게 뜨면 복사해서 일단 메모장 같은 곳에 저장해놓기





## Server.js || index.js 에서 DB접속하려면
 
1. 터미널 켜서 **npm install mongodb@3.6.4** 를 입력해서 라이브러리를 설치합니다.

      - MongoDB 접속을 쉽게 도와주는 라이브러리



2. server.js 상단 쯤에 다음 코드를 추가합니다. 필자는 server.js 입니다.


```
const express = require('express')
app.use(express.urlencoded({ extended: true }));
const app = express()
const MongoClient = require('mongodb').MongoClient


MongoClient.connect('님 접속 URL', function(에러, client){
  if (에러) return console.log(에러)
  app.listen(8080, function() {
    console.log('listening on 8080')
  })
})
```

## 부가 설명

- URL

   - mongodb+srv://**디비계정아이디:디비계정패스워드**@cluster0-qaxa3.mongodb.net/**데이터베이스이름**?retryWrites=true&w=majority



## 에러?

1. 접속 URL 양끝에 따옴표 잘있는지 확인

2. URL 안에 아이디 비번란에 Atlas 계정이 아니라 Database Access 메뉴에서 만든 DB 계정 넣었는지 다시 확인

3. URL 내에 비번 입력시 특수문자를 넣어야하시면 ([참고](https://docs.atlas.mongodb.com/troubleshoot-connection/#special-characters-in-connection-string-password)) 하십시오. 귀찮으면 계정만들 때 특수문자를 넣지말기

4. Network Access 메뉴에서 허용한 IP에서 접속하고 있습니까?

5. app. listen 코드를 저기로 옮긴게 맞는가?

6. 나머지는 오타
























































































































































































