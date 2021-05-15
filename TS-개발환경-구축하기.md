## 기본 환경 설정


1. brew install nodejs

2. npm install -g typescript
- 여기서 -g 플레그는 전역공간에 설치하라는 의미.

3. npm install -g ts-node
- ts 를 js 로 트렌스 한 다음 node 로 바로 실행할때 사용하는 툴

## 타입스크립트 프로젝트 만들기
### ts 개발은 nodejs 프로젝트를 만든 다음, 개발 언어를 타입스크립트로 설정하는 방식으로 진행

1. nodejs 프로젝트를 만들기 위해 package.json 을 생성
- npm init -y
__dddd