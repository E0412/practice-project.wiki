## 이클립스로 깃 커밋하기

처음 커밋하는 것이라면 
```
*repository 생성 

*깃 프로필 > settings > developer settings > personal access tokens을 들어가서 토큰을 생성해주는게 좋다

*생성한 후 코드를 캡쳐&복붙 후 꼭 백업해두자
```


>**커밋순서(이클립스)**
```
커밋할 자바 프로젝트 파일(폴더) 우클릭

team - share project > use or create repository in parent folder of project 체크 + 폴더 선택
(이클립스 내에 깃 허브 저장소 생성)

create repository 클릭


다시 자바 폴더 우클릭

team - add to index -> commit (커밋 메세지 입력해주기) // local pc 저장소에 저장
```
 

**깃에 소스코드 올리기**
```
team - push branch master 

repository url 복붙 후 아이디(닉네임)와 생성한 토큰을 패스워드로 입력해준다

preview 클릭 후 푸쉬 화면이 떴다면 finish를 눌러 닫아준다

```



 추가사항
---


커밋 후 변경된 코드를 올릴때 git staging을 이용하여 파일을 넣고 

commit and push를 이용해 한번에 커밋할 수 있다