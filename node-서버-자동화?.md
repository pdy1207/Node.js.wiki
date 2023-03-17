## node server / ctrl + c ... 귀찮다? 그럼 재실행을해보자 👍

### 설치 
```
npm install -g nodemon

실행은?
nodemon server.js <- 이건 다를 수 있음
```

### 빨간색으로 에러..?
![image](https://user-images.githubusercontent.com/110442250/225908436-1c336bfe-1c15-4a0d-9c0f-46d7ba9c6b70.png)
```
설치를 했는데 빨간글씨?
window 기준.

powershell(관리자권한) -> executionpolicy 입력 Restricted ? 권한을 막는다 라는뜻.. 그럼 해결책은?

set-executionpolicy unrestricted 입력! -> Y 
```
