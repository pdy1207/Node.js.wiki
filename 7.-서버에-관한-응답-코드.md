## 서버 응답코드

<p align="center">
  <img src="https://user-images.githubusercontent.com/110442250/226603977-5788b33e-b8bc-4533-9e82-0d6e2647fa35.png" >
<p>

## 대충 서버에러일 경우!
```
서버에러일 경우엔 500, 이상한 요청일 경우 400 이렇게 대충 적어보내셔도 무방하지만 

정확히 적으시면 테스트할 때 어떤 문제인지 약간 더 쉽게 파악가능합니다.

그래서 server.js에서 DELETE요청시 성공/실패 코드를 보내도록 합시다. 
```