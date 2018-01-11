■ angular 실습 (2018.01.10)
1. node 사이트에서 노드 다운로드
1) 노드 다운로드 후 설치
https://nodejs.org/en/
8.9.4 LTS 안정화 버전 다운로드 및 설치 (윈도우 64bit)

2) 타입스크립트 설치
- 노드 설치 명령어(윈도우 명령창)
npm install -g typescript
참고 : http://www.typescriptlang.org/index.html#download-links

3) 환경변수 등록 할 node global path 기록
C:\Users\kosta\AppData\Roaming\npm\node_modules

2. webstorm IDE 다운로드
http://www.jetbrains.com/
Tools -> WebStorm 다운로드 및 설치

1) Car.ts 작성 및 테스트 실행
모두 작성 후 왼쪽 하단에 terminal 오픈 후 아래 컴파일 명령어 실행
2) 컴파일
해당 소스 경로 이동 후 tsc Car.ts
3) node 로 작성된 ts 실행
node Car

3. angular 참고 소스 링크
https://seccoding.github.io/

1) angular 프로젝트 생성
2) 기본 depenencies 설치
npm install --save Dependency_Name
@angular/common
@angular/compiler
@angular/core
@angular/platform-browser
@angular/platform-browser-dynamic
@angular/forms
@angular/http
concurrently
core-js
es6-shim
lite-server
reflect-metadata
rxjs
systemjs
zone.js

npm install --save core-js es6-shim lite-server reflect-metadata rxjs systemjs zone.js
npm install --save @angular/forms
3) 기본으로 설치되는 node modules 라이브러리를 모두 삭제
4) 위에서 지정한 dependecies 라이브러리만 재설치(배포 시 필요한 라이브러리만 배포하기 위함)
npm install
5) npm install -g typings

6) 교재의 모든 설정 js, json, app main.ts, index.html 들을 작성

7) package.json 에 작성한 script의 명령어 기준으로 실행
npm start

8) 화면에 데이터 바인딩 된 hello 출력


***

single page application

# 교육 소스 위치  
https://github.com/seccoding/Angualr2-4-Sample 
