## 코딩 스타일
### Prettier 설정
- 들여쓰기 단위는 공백 2개씩으로 한다\.
- 작은 따옴표를 사용한다\. 단, _\.jsx_ 또는 _\.tsx_ 파일에서는 혼용을 허용한다\.
- Print Width 속성은 100자로 설정한다\.

## 작명
### 변수
- 카멜 표기법을 사용한다\.\
  **예\)** sampleVariable

### 함수
- 카멜 표기법을 사용한다\.\
  **예\)** sampleFunction\(\)

### 함수형 컴포넌트
- 파스칼 표기법을 사용한다\.\
  **예\)** **파일명:** SampleComponent\.tsx, **태그 문법:** \<SampleComponent /\>

### TypeScript
- type 키워드를 사용하여 타입을 정의한다\.
- Props 타입의 이름은 '**\<컴포넌트 이름\>Props**'와 같이 작성한다\.\
  **예\)** SampleComponentProps
- ***BE***로부터 domain entity를 전달받을 때 정의한 타입\(_src/models_ 폴더 속의\)의 멤버의 이름은 모두 소문자로 작성한다\.\
  **예\)** travelid, userid, startdate, 그리고 enddate 등

## 폴더 구조
### 페이지 컴포넌트
- ***src*** 폴더 하위의 _pages_ 폴더 경로에 구현한다\.
- _pages_ 폴더 바로 아래의 index\.ts 파일을 이용한다\. ***\(export\)***

### 일반 컴포넌트
- 공통 컴포넌트
  - ***src*** 폴더 하위의 _components/common_ 폴더 경로에 구현한다\.
  - props\.model\.ts 파일에 공통 컴포넌트의 props 타입을 정의한다\.
- 화면별 컴포넌트