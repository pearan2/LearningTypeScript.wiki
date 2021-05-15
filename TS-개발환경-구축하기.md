## 기본 환경 설정


1. brew install nodejs

2. npm install -g typescript
- 여기서 -g 플레그는 전역공간에 설치하라는 의미.

3. npm install -g ts-node
- ts 를 js 로 트렌스 한 다음 node 로 바로 실행할때 사용하는 툴

## 타입스크립트 프로젝트 만들기
### ts 개발은 nodejs 프로젝트를 만든 다음, 개발 언어를 타입스크립트로 설정하는 방식으로 진행

### 1. nodejs 프로젝트를 만들기 위해 package.json 을 생성
- npm init -y
- package.json 은 nodejs가 관리하는 패키지 관리 파일로서, 프로젝트 정보와 관련 패키지가 기록됩니다. 이 파일을 이용해 프로젝트를 개발하고, 실행하는데 필요한 패키지를 관리 할 수 있습니다.
- 이제부터 npm install 을 통해 해당 프로젝트에 필요한 오픈소스패키지를 설치할 텐데, 이때 자동으로 package.json 에 기록됩니다. 
- 따라서 프로젝트를 실행할 때 어떤 패키지가 필요한지 알 수 있습니다.
- npm install --save [name]    :   [name] 패키지 정보가 package.json 파일의 dependencies 항목에 등록됩니다. (단축옵션 -S)
- npm install --save-dev [name]    :   [name] 패키지 정보가 package.json 파일의 devDependencies 항목에 등록됩니다. (단축옵션 -D)
- npm install -D typescript ts-node
- npm install -D @types/node   :    js 의 기본 타입들에 대한 정보

### 2. tsconfig.json 만들기
- tsc --init

- 안에 옵션들은 알아서 정리해서 사용. 추후에 추가