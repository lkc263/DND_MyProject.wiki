# GitHub
#### 1.　POSIX CLI
(portable operating system interface)
## 1) 소개
∙ 다른 언어를 사용할 때 필요하다.
∙ 운영체제 저장공간 적게 차지한다.
∙ 사용되는 운영체제 Unix, Linux, MacOS
∙ Windows, IOS, Android :
- emulator를 이용하여 제어한다.
- posix server, secure shell을 이용하여 제어한다.
- git bash : Windows 운영체제 제어(리눅스 terminal과 유사)
## 2) File, Directory
∙ File
- create : editor
- read : editor, cat, ls
- update : editor, mv
- delete : rm
∙ Directory
- create : mkdir
- read : ls
- update : mv
- delete : rm
## 3) 디렉터리 사용
∙ pwd : print working directory
∙ home directory : 기본적으로 터미널 열었을 때 위치
∙ cd : change directory
- cd / : 최상위 디렉터리
- cd ~ : 자신의 홈디렉터리로 이동
## 4) 현재 디렉토리의 상태보기와 명령어의 형식

## 1)　git
- command line에서 사용되는 프로그램


#### 2. githup 실행하기
- git init
- git remote add origin (repository address : githup 주소)
∙ push 전엔 pull이 있다.
- git pull origin master
: 지정 해놓은 Repository에서 끌어온다. (수정 사항 가져온다.)
- git status
: 현재 Git과의 상태를 Check
- git add . (or git add -A)
: 변경된 파일들을 모두 Tracking!
- git commit -m "message"
: 인식 할 수 있는 commit을 달아준다.
(변경사항 업로드 했을 때, 나 또는 다른 팀원에게 알려주는 commit)
- git push origin master : : 실제로 Git에 PUSH, push 할 때 로그인 화면 창 등장
- git push -f origin master (git push -u origin master)
: git push 명령을 사용할 때 로컬 참조의 조상이 아닌 원격 참조를 업데이트하는 것을 거부한다. 또는 현재 값이 예상과 일치하지 않는 원격 참조를 업데이트하는 것을 거부한다.
로컬 참조가 아닌 원격 참조일 때 git push -f를 사용한다. (--force-with-lease)

## * github에 파일 업데이트 하기
- git add .
: 변경된 파일들을 모두 Tracking!
- git commit -m "message"
: 인식 할 수 있는 commit을 달아준다. (commit : 저장)
- git push origin master
: 실제로 Git에 PUSH, push 할 때 로그인 화면 창 등장

### ∙ 실행이 안될 때
- github은 해당 android_project에서 명령문을 작성해야한다.
- git remote -v : 실행 안된 이유 확인
- git remote set-url origin 주소
- git push origin master
### ∙ github에서 폴더 삭제할 때
- git rm --cached -r 폴더이름 : 원격 저장소에 있는 파일을 삭제, 로컬 저장소에 있는 파일은 삭제하지 않는다.
- git rm 폴더이름 : 원격 저장소와 로컬 저장소에 있는 파일을 삭제한다.
- git commit -m "github에서 업데이트 확인문“ : 어떤 순간 작업공간의 상태를 저장
- git push -f origin master : git에 push한다.
### ∙ Create new file을 할 때
∙ Project/(파일 경로) 일 때
- 삽입 : 파일이름 입력/ => Project/파일이름 입력/
- 삭제 : Project/파일이름 입력/../ => Project/

## * github을 사용하기 위해 github만 사용할 수 있는 디렉터리를 생성해야한다.

#### 3. github에서 
∙ Create a new repository
- Repository name : 저장소 이름
∙ <> Code를 볼 때 (소스 올리는 곳)
- 61,475 commits : 이 project가 61,475번의 변화 version으로 이루어져 있다.
- Contributors 1,433 : 1,433 명이 협업하고 있다.
- ★ star 31.5k : 31.5 * 1000 명이 좋아요를 눌렀다.
- watch : 구독하다.
- fork : 복제 (Fork 18.3k : 18.3 * 1000명이 복제했다.)
- README.md : 생성한 파일 소개, 작성하는 곳
∙ issues
- 게시판, 문제점, 의사소통 등 의논하는 곳
- issues에서 문서 작업할 때
## 1) Assignees : 담당자 호출
## 2) Labels
- bug : 버그와 관련된 issues다.
- duplicate : 이전에 제출된 issues가 있으므로 close해도 괜찮을 것 같다.
- enhancement : 기능 개선할 때 사용한다.
- invalid : 작성되어있는 issues가 현재 유효하지 않다.
- question : 질문이 있을 때 사용한다.
## 3) Close issue : issue를 해결했을 때 사용
∙ Pull requests
- 복제한 후, 해당 소스를 변경하였을 때 괜찮다면 해당 주인에게 요청한다.
∙ Wiki
- project를 진행하다 보면 지식을 정리할 때 사용한다.
- 여러 가지 지식들을 작성한다.
- project와 관련된 지식들을 체계적으로 관리할 수 있는 도구
ex) 만들고 있는 소프트웨어에 대한 설명서, 프로젝트 참여하는 방법 등 작성
∙ Insights
- Pulse : 종합적으로 진행상황
- Contributors : 공헌자, 각자 프로젝트 관심도를 알 수 있다. (수정 : +, - 그래프)
- Commits : 얼마나 변경이 자주 일어나는지 확인할 수 있다.
- Code frequency : 현재 Code가 얼마나 활발하게 작성되고 있는지 확인할 수 있다.
- Fork : 현재 보고 있는 저장소, 자신의 경로로 복제
- Network : 더 디테일하게 볼 수 있다.


∙ 팀원 초대하기
- Settings -> Manage access -> Invite a collaborator
- email, github id 입력으로 팀원 초대


# 2주차 때 해야할 내용
## 프론트엔드 (내가 포함된 곳)
- 화면설계 필요한 PAGE 최대한 정한 후, 각자 할 부분 정하기
- 디자이너 작성한 내용을 통해서 어떻게 구현하면 좋을지 생각하기
- 어떤 페이지를 작성할지 정하기
- 화면 구성하기, 화면 나누기
* 3주차 부터 개발 시작! *

## 백엔드
- 스프링 + mysql 공부, 비즈니스 로직, DB 세팅
* 3주차부터 개발 시작 후 중간 발표 후 미흡한 부분이나 미완성한 부분 완성하고 버그 fix

## 디자이너
- 2주차에 사용자 리서치, 필드 리서치를 하고 화면설계도 한 후에 주차별 과제를 따라간다.

