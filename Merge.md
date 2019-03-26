## 방법1.
````
git merge 브랜치명 // 작업후 머지를 원하는 브런치( 대게 master) 로 체크아웃하고 원하는 브런치를 머지한다.
git add "파일명" // 충돌후 파일을 정비(?수정)하고, 파일을 다시 올려준다.
git commit -m “commitMessage” // commit 한다
````
## 방법2.
````
git rebase master //  issue-2에 와서 master 로 rebase를 바꾼다
	- 상황설명 1. master , issue-1, issue-2
	- 상황설명 2. 다른브랜치(issue-2)에서 작업을한경우 master 브런치와 나는 지금 다르다. 
	- 상황설명 3. master는 이미 다른브런치(issue-1)를 병합되어있다. 
	- 상황설명 4. branch 가 두갈래로 갈라져있음
		- branch1 : master + issue-1
		- branch2 :  issue-2
git add "파일명" // 충돌후 파일을 정비(?수정)하고, 파일을 다시 올려준다
git rebase —continue // rebase 사용시 commit 명령어임
git rebase —abort // rebase 취소할시 사용함
git check master // 다시 master로 돌아와서 
git verse issue3 // 머지해준다 
git branch -d 브랜치명 // 쓸모없는 브랜치는 삭제
````