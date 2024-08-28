# 설명
여러 훅에 대한 사용 가이드가 서술된 문서입니다!


# useDetectOutsideClick 사용 가이드

## 1. 훅의 목적
useDetectOutsideClick 훅은 특정 요소 외부를 클릭했을 때 이를 감지하고 원하는 동작을 수행할 수 있게 해줌

## 2. 기본 사용법

```typescript
import { useRef, useState } from 'react';
import { useDetectOutsideClick } from './hooks/useDetectOutsideClick';

const Component = () => {
  const [isActive, setIsActive] = useState(false);
  const wrapperRef = useRef(null);
  
  useDetectOutsideClick(wrapperRef, () => setIsActive(false));

  return (
    <div ref={wrapperRef}>
      <button onClick={() => setIsActive(!isActive)}>Toggle</button>
      {isActive && <div>Content</div>}
    </div>
  );
};
```

## 3. 파라미터 설명
- `refs`: 외부 클릭을 감지할 영역을 지정하는 React ref 배열
- `onClickOutside`: 외부 클릭 시 실행될 콜백 함수

## 4. 주의사항
- refs에서 ref를 배열로 전달할 수 있으며, 전달된 요소 그 어떤것도 클릭하지 않았을 때 (완전한 외부) 콜백이 동작함

## 5. 고급 사용법
콜백 함수 내에서 아래처럼 조건부로 동작하게 하면 훅이 동작하지 않게 할 수도 있음

```typescript
  const handleOutsideClick = () => {
    if (doNotCloseOnOutsideClick) return;
    if (isTrigger) setIsTrigger(false);
  };

  useDetectOutsideClick([triggerRef, popoverRef], handleOutsideClick);
```