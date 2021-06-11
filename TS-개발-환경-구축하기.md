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

```
{
	"compilerOptions": {
	  /* Visit https://aka.ms/tsconfig.json to read more about this file */
  
	  /* Basic Options */
	  // "incremental": true,                         /* Enable incremental compilation */
	  "target": "es5",                                /* Specify ECMAScript target version: 'ES3' (default), 'ES5', 'ES2015', 'ES2016', 'ES2017', 'ES2018', 'ES2019', 'ES2020', or 'ESNEXT'. */
	  "module": "commonjs",                           /* Specify module code generation: 'none', 'commonjs', 'amd', 'system', 'umd', 'es2015', 'es2020', or 'ESNext'. */
	  // "lib": [],                                   /* Specify library files to be included in the compilation. */
	  // "allowJs": true,                             /* Allow javascript files to be compiled. */
	  // "checkJs": true,                             /* Report errors in .js files. */
	  // "jsx": "preserve",                           /* Specify JSX code generation: 'preserve', 'react-native', 'react', 'react-jsx' or 'react-jsxdev'. */
	  // "declaration": true,                         /* Generates corresponding '.d.ts' file. */
	  // "declarationMap": true,                      /* Generates a sourcemap for each corresponding '.d.ts' file. */
	  "sourceMap": true,                           /* Generates corresponding '.map' file. */
	  // "outFile": "./",                             /* Concatenate and emit output to single file. */
	  "outDir": "dist",                              /* Redirect output structure to the directory. */
	  // "rootDir": "./",                             /* Specify the root directory of input files. Use to control the output directory structure with --outDir. */
	  // "composite": true,                           /* Enable project compilation */
	  // "tsBuildInfoFile": "./",                     /* Specify file to store incremental compilation information */
	  // "removeComments": true,                      /* Do not emit comments to output. */
	  // "noEmit": true,                              /* Do not emit outputs. */
	  // "importHelpers": true,                       /* Import emit helpers from 'tslib'. */
	  "downlevelIteration": true,                  /* Provide full support for iterables in 'for-of', spread, and destructuring when targeting 'ES5' or 'ES3'. */
	  // "isolatedModules": true,                     /* Transpile each file as a separate module (similar to 'ts.transpileModule'). */
  
	  /* Strict Type-Checking Options */
	  "strict": true,                                 /* Enable all strict type-checking options. */
	  "noImplicitAny": false,                       /* Raise error on expressions and declarations with an implied 'any' type. */
	  // "strictNullChecks": true,                    /* Enable strict null checks. */
	  // "strictFunctionTypes": true,                 /* Enable strict checking of function types. */
	  // "strictBindCallApply": true,                 /* Enable strict 'bind', 'call', and 'apply' methods on functions. */
	  // "strictPropertyInitialization": true,        /* Enable strict checking of property initialization in classes. */
	  // "noImplicitThis": true,                      /* Raise error on 'this' expressions with an implied 'any' type. */
	  // "alwaysStrict": true,                        /* Parse in strict mode and emit "use strict" for each source file. */
  
	  /* Additional Checks */
	  // "noUnusedLocals": true,                      /* Report errors on unused locals. */
	  // "noUnusedParameters": true,                  /* Report errors on unused parameters. */
	  // "noImplicitReturns": true,                   /* Report error when not all code paths in function return a value. */
	  // "noFallthroughCasesInSwitch": true,          /* Report errors for fallthrough cases in switch statement. */
	  // "noUncheckedIndexedAccess": true,            /* Include 'undefined' in index signature results */
	  // "noPropertyAccessFromIndexSignature": true,  /* Require undeclared properties from index signatures to use element accesses. */
  
	  /* Module Resolution Options */
	  "moduleResolution": "node",                  /* Specify module resolution strategy: 'node' (Node.js) or 'classic' (TypeScript pre-1.6). */
	  "baseUrl": ".",                             /* Base directory to resolve non-absolute module names. */
	  "paths": {"*": ["node_modules/*"]},                                 /* A series of entries which re-map imports to lookup locations relative to the 'baseUrl'. */
	  // "rootDirs": [],                              /* List of root folders whose combined content represents the structure of the project at runtime. */
	  // "typeRoots": [],                             /* List of folders to include type definitions from. */
	  // "types": [],                                 /* Type declaration files to be included in compilation. */
	  // "allowSyntheticDefaultImports": true,        /* Allow default imports from modules with no default export. This does not affect code emit, just typechecking. */
	  "esModuleInterop": true,                        /* Enables emit interoperability between CommonJS and ES Modules via creation of namespace objects for all imports. Implies 'allowSyntheticDefaultImports'. */
	  // "preserveSymlinks": true,                    /* Do not resolve the real path of symlinks. */
	  // "allowUmdGlobalAccess": true,                /* Allow accessing UMD globals from modules. */
  
	  /* Source Map Options */
	  // "sourceRoot": "",                            /* Specify the location where debugger should locate TypeScript files instead of source locations. */
	  // "mapRoot": "",                               /* Specify the location where debugger should locate map files instead of generated locations. */
	  // "inlineSourceMap": true,                     /* Emit a single file with source maps instead of having a separate file. */
	  // "inlineSources": true,                       /* Emit the source alongside the sourcemaps within a single file; requires '--inlineSourceMap' or '--sourceMap' to be set. */
  
	  /* Experimental Options */
	  // "experimentalDecorators": true,              /* Enables experimental support for ES7 decorators. */
	  // "emitDecoratorMetadata": true,               /* Enables experimental support for emitting type metadata for decorators. */
  
	  /* Advanced Options */
	  //"skipLibCheck": true,                           /* Skip type checking of declaration files. */
	  //"forceConsistentCasingInFileNames": true        /* Disallow inconsistently-cased references to the same file. */
	},
	"include" : ["src/**/*"]
}
  
```