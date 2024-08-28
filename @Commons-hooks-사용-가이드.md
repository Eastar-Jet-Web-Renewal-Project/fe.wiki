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

# useTrackElementPosition 사용 가이드

## 1. 훅의 목적
useTrackElementPosition 훅은 특정 DOM 요소의 위치를 실시간으로 추적하여 해당 요소의 x, y 좌표 제공
동적으로 변하는 요소의 위치를 지속적으로 모니터링해야 할 때 유용

## 2. 기본 사용법

```typescript
import { useRef } from 'react';
import { useTrackElementPosition } from './hooks/useTrackElementPosition';

const Component = () => {
  const elementRef = useRef<HTMLDivElement>(null);
  const position = useTrackElementPosition(elementRef);

  return (
    <div ref={elementRef}>
      현재 위치: x={position.x}, y={position.y}
    </div>
  );
};
```

## 3. 파라미터 설명
- `trackElementRef`: 위치를 추적할 요소에 대한 React ref 객체

## 4. 반환값
- `position`: 추적 중인 요소의 현재 위치를 나타내는 객체
  - `x`: 요소의 x 좌표 (숫자)
  - `y`: 요소의 y 좌표 (숫자)

## 5. 주의사항
- 내부적으로 `requestAnimationFrame`을 사용하여 지속적으로 요소의 위치를 업데이트
성능에 영향을 줄 수 있으므로 필요한 경우에만 사용해야 함
- 컴포넌트가 언마운트될 때 자동으로 `cancelAnimationFrame`을 호출하여 메모리 누수를 방지

## 6. 고급 사용법
Popover 컴포넌트와 함께 사용하여 동적으로 위치가 변하는 팝오버를 구현할 수 있음

```typescript
import { useRef, useState } from "react";
import { useTrackElementPosition } from "./hooks/useTrackElementPosition";
import { useDetectOutsideClick } from "./hooks/useDetectOutsideClick";

const PopoverComponent = () => {
  const [isOpen, setIsOpen] = useState(false);
  const triggerRef = useRef<HTMLButtonElement>(null);
  const popoverRef = useRef<HTMLDivElement>(null);

  const { x, y } = useTrackElementPosition(triggerRef);

  useDetectOutsideClick([triggerRef, popoverRef], () => setIsOpen(false));

  return (
    <>
      <button ref={triggerRef} onClick={() => setIsOpen(!isOpen)}>
        Toggle Popover
      </button>
      {isOpen && (
        <div
          ref={popoverRef}
          style={{
            position: 'absolute',
            left: x,
            top: y + (triggerRef.current?.clientHeight || 0),
          }}
        >
          Popover 내용
        </div>
      )}
    </>
  );
};
```