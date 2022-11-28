## 공통
### Naming Convention
- 변수명,함수명: `cammelCase`
- 상수: `SNAKE_CASE`
- 클래스명, 컴포넌트명: `PascalCase`
- 정적 파일명: `kebab-case.svg`
- 타입: `~Type`(suffix)

### 경로
- 기본적으로 절대 경로를 사용한다.
- Path alias는 `src` 폴더를 기준으로 1 depth 아래의 폴더에 지정한다.
- 상대 경로의 사용은 같은 폴더 안에 있는 파일끼리만 사용이 가능하다. 

<br/>

## TypeScript

- interface: suffix 로 `Type` 을 붙인다.
- type, interface: PascalCase 를 따른다.

<br>

## 프론트엔드
### React
- 전역 스타일 관련 설정은 `styles` 폴더 내에 위치한다.
- 컴포넌트 폴더
  - Naming: `PascalCase`로 표시한다. (pages 폴더명은 `Page` Suffix를 붙인다. (ex. MainPage))
  - 내부 파일 구조: `index.tsx`, `styles.tsx`
  - 공통 컴포넌트는 `src/components/common` 폴더 안에서 관리한다.

### styled-components 네이밍 규칙
- 최상위 컴포넌트
  - `[컴포넌트명]Layout`
- 각 태그들의 컴포넌트
  - div: `[컴포넌트명]Box`
  - section: `[컴포넌트명]Section`
  - ul: `[컴포넌트명]List`
  - li: `[컴포넌트명]Item`
  - p: `[컴포넌트명]Paragraph`
  - span: `[컴포넌트명]Span`
- 컴포넌트들을 묶어주는 컴포넌트
  - `[컴포넌트명]Row/Col`
