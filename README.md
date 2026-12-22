# React Animation

CSS 애니메이션 코드를 수정하고 변경된 결과를 바로 확인할 수 있는 사이트

## 사용 방법

### 1. 애니메이션 선택

왼쪽 목록에서 원하는 효과를 선택한다.
오른쪽에 선택한 효과의 미리보기와 CSS 코드가 표시된다.

### 2. 코드 수정

**Bounce**를 선택한 후 편집기에서 `scale(1.1)`을 `scale(1.5)`로 변경한다.
미리보기 상자에 마우스를 올리면 기존 크기의 1.5배로 확대된다.

## 미리보기

[애니메이션 목록](src/animations/AnimationLibrary.ts)에 효과별로 이름과 CSS 코드를 저장한다.
[Ace Editor](src/components/AnimationDisplay.tsx)에서 코드를 수정할 때마다 변경된 값을 미리보기 상자의 스타일에 적용한다.

## 실행 방법

```sh
npm ci
npm run dev
```

대소문자를 구분하는 환경에서는 `animationLibrary`로 작성된 import 경로를 실제 파일명인 `AnimationLibrary.ts`에 맞게 수정해야 한다.
