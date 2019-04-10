**환경설정**

````git —version 내깃버전확인후 (없으면 깔아야지)````  

**origin으로**
````
git —init //로컬레파지토리에 설정
git clone ADDRESS //기존저장소에서 가져옴
git config username "USERNAME" //-global을 붙이는경우는 전체 깃에 공통네임을 쓸때
git config e-mail "emaeil@agneaf.com" // -global을 붙이는경우는 전체 깃에 공통네임을 쓸때
git config --list // 현재 설정상태확인
````  

**새로만들어셋팅**
````
git remote rm origin // 원격저장소연결 하기위해 나의 origin을 만들어주고
git remote add origin 원격지주소 // 원격지와 연결해준다.
````
**깃헙페이지인 웹에서 README.md 를 만들고 수정하면 쉽다 (브라우저에서 제공함) 만들고나서 직접 내컴에 가져와도 된다.**

**파일가져오는법**
git pull  // 가져와서 병합되는것
git fetch // 로그를 가져오긴 함 (FETCH_HEAD) 생김 

**내가 작업한 파일을 올리는법**

````
git commit -m “commitMessage”
git remote -v // 현재 연결상태 확인
git remote rm origin // 원격저장소연결 하기위해 나의 origin을 만들어주고
git push origin master // 마스터 브런치로 올려주면 됌
````
**브랜치**

````
git branch // 현재 있는 브랜치를 보여줌
git branch 브랜치명 // 브랜치를 만들어준다.
git checkout 브랜치명 // 해당브런치로 이동한후 작업한다. 
…
