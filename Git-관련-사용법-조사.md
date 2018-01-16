# git 허브 사용법1  
https://github.com/tadkim/infra/wiki/GitHub-::-%EA%B9%83%ED%97%88%EB%B8%8C-%EC%82%AC%EC%9A%A9%EB%B2%95-1

Issue : GitHub는 기능에 대해 논의하거나 버그를 추적하거나 혹은 두 가지 경우 모두  
사용될 수 있는 Issue라는 기능을 갖고 있다.  
Wiki : Ward Cunningham이 최초로 개발하였다.  
>wiki는 링크들 간을 연결해 간단하게 웹페이지를 만드는 방법이다.


GitHub 프로젝트는 문서 작성에 자주 Wiki를 사용한다.


# git 허브 사용법2  
https://github.com/tadkim/infra/wiki/GitHub-::--%EA%B9%83%ED%97%88%EB%B8%8C-%EC%82%AC%EC%9A%A9%EB%B2%95-2

pull request와 issue의 차이 : pull request가 완료도니 작업의 통합에 이용되는 반면,  
Issue는 버그 또는 노의하거나 개발해야하는 새로운 기능 요구사항을 설명하는 데 이용한다.

- [git 주요 명령어 https://github.com/tadkim/infra/wiki/Git-::-%EC%A3%BC%EC%9A%94-%EB%AA%85%EB%A0%B9%EC%96%B4](https://github.com/tadkim/infra/wiki/Git-::-%EC%A3%BC%EC%9A%94-%EB%AA%85%EB%A0%B9%EC%96%B4)

> rebase Forward-port 지역 저장소의 Commit을 업데이트 된 상위 HEAD에 전달.  
(Forward-port local commits to the updated upstream head)


<hr/>

## merge 와 rebase 의 차이  
[참고링크1 http://dogfeet.github.io/articles/2012/git-merge-rebase.html](http://dogfeet.github.io/articles/2012/git-merge-rebase.html)  
[참고링크2 https://git-scm.com/book/ko/v1/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-Rebase%ED%95%98%EA%B8%B0](https://git-scm.com/book/ko/v1/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-Rebase%ED%95%98%EA%B8%B0)  
[참고링크3 http://blog.appkr.kr/work-n-play/git-rebase/](http://blog.appkr.kr/work-n-play/git-rebase/)  


>merge를 하면 branch를 생성한 시점의 베이스를 기준으로 합병이 된다  
rebase는 'git rebase 브랜치' 에서 지정한 브랜치를 베이스로 기준 삼아 합병이 된다  
[출처] https://blog.naver.com/skout90/221011007547

### git merge 관련 베스트 블로그
http://fsd-jinss.tistory.com/45  
http://recoveryman.tistory.com/321?category=635733  

https://jbt.github.io/markdown-editor/  

https://gracefulsoul.github.io  

지킬 나우 기본세팅이요 ㅋㅋ


GIT : 기본 개념 및 사용법  
1. Working Directory : 커밋하기 전  
2. Staging Area : 커밋 대기 상태  (modify 된 파일 (add명령어로 커밋 예약된 파일들))
3. git directory : 커밋 완료  

기초 명령  
1. fetch : 로컬에 없고 리모트에 있는 데이터를 가져옴  
2. pull : fetch 후 자동으로 merge  
3. push : 커밋  



