# UI 컴포넌트 사용 가이드

## 목차
1. [Typography](#typography)
2. [Button](#button)
3. [SingleLineInput](#singlelineinput)
4. [Flex, Row, Column](#flex-row-column)
5. [Divider & DividerList](#divider--dividerlist)
6. [SVG Components](#svg-components)

## Typography

Typography 컴포넌트는 일관된 텍스트 스타일을 제공합니다.

### 사용 예시:
```jsx
import Typography from '@commons/components/Default/Typography/Typography';

<Typography type="Hero" size="1" weight="bold" color="primary">
  제목 텍스트
</Typography>
```

### Props:
- `type`: TypographyType ("Hero" | "Heading" | "subHeading" | "body")
- `size`: TypographySize (타입에 따라 다름, 예: "1" | "2" | "3")
- `weight`: TypographyWeight ("extraBold" | "bold" | "semiBold" | "normal" | "light")
- `color`: Theme | string

## Button

Button 컴포넌트는 클릭 가능한 버튼을 렌더링합니다.

### 사용 예시:
```jsx
import Button from '@commons/components/Default/Button/Button';

<Button
  content="Click me"
  onClick={handleClick}
  style="Filled"
  disabled={false}
/>
```

### Props:
- `content`: string (버튼 텍스트)
- `onClick`: () => void (클릭 핸들러)
- `style`: ButtonVariant ("Elevated" | "Filled" | "FilledTonal" | "Outlined" | "Text")
- `disabled`: boolean

## SingleLineInput

SingleLineInput 컴포넌트는 한 줄 텍스트 입력을 위한 입력 필드를 제공합니다.

### 사용 예시:
```jsx
import SingleLineInput from '@commons/components/Default/Input/SingleLineInput';

<SingleLineInput
  value={inputValue}
  onChange={handleInputChange}
  style="Filled"
  placeholder="Enter text..."
/>
```

### Props:
- `value`: string (입력 필드의 현재 값)
- `onChange`: (value: string) => void (값 변경 핸들러)
- `style`: SingleLineInputVariant ("Filled" | "Outlined" | "Text")
- `disabled`: boolean
- `placeholder`: string
- `type`: InputHTMLAttributes<HTMLInputElement>["type"]

## Flex, Row, Column

Flex, Row, Column 컴포넌트는 flexbox 레이아웃을 쉽게 구현할 수 있게 해줍니다.

### 사용 예시:
```jsx
import { Flex, Row, Column } from '@commons/components/Default/Layer';

<Flex $direction="column" $justify="flex-start" $align="center" $gap={10}>
  <div>Item 1</div>
  <div>Item 2</div>
</Flex>

<Row justify="flex-start" align="center" gap={10}>
  <div>Item 1</div>
  <div>Item 2</div>
</Row>

<Column justify="center" align="flex-start" gap={20}>
  <div>Item 1</div>
  <div>Item 2</div>
</Column>
```

### Props (Flex):
- `$direction`: "row" | "column"
- `$justify`: "center" | "flex-start" | "flex-end"
- `$align`: "center" | "flex-start" | "flex-end"
- `$gap`: number

### Props (Row & Column):
- `justify`: "center" | "flex-start" | "flex-end"
- `align`: "center" | "flex-start" | "flex-end"
- `gap`: number

## Divider & DividerList

Divider 컴포넌트는 구분선을 렌더링하고, DividerList는 요소들 사이에 구분선을 포함하여 렌더링합니다.

### 사용 예시:
```jsx
import Divider from '@commons/components/Default/Divider/Divider';
import DividerList from '@commons/components/Default/Divider/DividerList';

<Divider isVertical={false} />

<DividerList isVertical gap={10}>
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</DividerList>
```

### Props (Divider):
- `isVertical`: boolean

### Props (DividerList):
- `isVertical`: boolean
- `gap`: number
- `className`: string

## SVG Components

SVG 컴포넌트들은 로고와 SNS 아이콘을 제공합니다.

### 사용 예시:
```jsx
import S from '@commons/components/Default/Images/SvgComponents';

<S.Logo />
<S.SNS.Google />
<S.SNS.Facebook />
<S.SNS.Kakao />
<S.SNS.Apple />
```