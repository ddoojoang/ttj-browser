# Architecture Guide

## 시스템 구조

[다이어그램 또는 설명 추가]

## 주요 모듈

| 모듈 | 경로 | 설명 |
|------|------|------|
| - | - | - |

## 데이터 플로우

[데이터 흐름 설명]

## IPC 채널 (Electron 프로젝트 시)

| Channel | Direction | Description |
|---------|-----------|-------------|
| - | - | - |

---

## 함수 호출 트리 (작업 완료 후 기록 필수)

> AI가 함수를 추가/수정할 때마다 이 섹션 업데이트

### 템플릿

```
[기능명]
mainFunction(input)
  ├─ validateInput(input)
  │   ├─ checkType(input)
  │   └─ checkRange(input)
  ├─ processData(validated)
  │   └─ transformItem(item) × N
  └─ [ASYNC] saveResult(processed)
```

### 데이터 흐름 템플릿

```
Raw Input
  ↓ [validate]
Validated
  ↓ [process]
Processed
  ↓ [save]
Result
```

---

## UI 이벤트 플로우 (버튼 클릭 시 기록 필수)

> 모든 사용자 인터랙션의 전체 프로세스 기록

### 템플릿

```
[버튼명] 클릭

[User Click] "버튼명"
  ↓
handleClick(event)
  ↓
[UI] 로딩 상태
  ↓
[Validation] validateForm(data)
  ↓
[API/IPC] submitData(validated)
  ↓
[Success] updateState() / [Error] showError()
```

---

## 실제 호출 트리

[여기에 실제 함수 호출 트리 기록]

---

## 실제 UI 플로우

[여기에 실제 UI 이벤트 플로우 기록]
