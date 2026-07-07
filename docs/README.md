# Documentation Structure

> **AI-Native Development** 문서 구조
>
> AI가 컨텍스트 없이도 작업을 이어받을 수 있도록 설계된 문서 시스템

## 핵심 원칙

1. 문서 먼저 → 구현 나중 (Design-First)
2. 모든 UI 요소는 등록 후 구현 (Registry Pattern)
3. 구현 시 반드시 문서 업데이트 (Living Documentation)
4. 다음 AI가 읽을 수 있도록 명확하게 (AI-Readable)

## 문서 구조

| 파일 | 역할 |
|------|------|
| `README.md` | 이 파일 (문서 가이드) |
| `UI-REGISTRY.md` | 🔥 핵심: 모든 UI 요소 + 구현 매핑 |
| `DESIGN.md` | 디자인 시스템 (색상, 타이포, 컴포넌트) |
| `CONVENTIONS.md` | 🔥 코딩 규칙 (함수형 10가지 황금 규칙) |
| `guide.md` | 아키텍처 & 데이터 플로우 + 함수 호출 트리 |
| `DEVLOG.md` | 개발 기록 (날짜별 작업 내용 + Agent ID) |

## AI 작업 워크플로우

### 새 기능 구현 시
1. `docs/UI-REGISTRY.md` 읽기 → 해당 요소 찾기 (Status 확인)
2. `docs/DESIGN.md` 참조 → 스타일 가이드 확인
3. 구현 진행 → 해당 파일 수정
4. `docs/UI-REGISTRY.md` 업데이트 → Implementation 열에 "파일:함수()" 기록, Status를 ✅로 변경
5. `docs/DEVLOG.md` 기록 → 날짜/시간 + Agent ID + 작업 내용

### 버그 수정 시
1. `docs/UI-REGISTRY.md`에서 관련 요소 찾기
2. Implementation 열 확인 → 해당 파일로 이동
3. 수정 후 필요시 문서 업데이트

## Status 아이콘 의미

| 아이콘 | 의미 |
|--------|------|
| ✅ | 완전 구현 - 프론트엔드 + 백엔드 모두 동작 |
| ⚠️ | 부분 구현 - UI만 있거나, state만 연결됨 |
| ❌ | 미구현 - HTML만 존재, 기능 없음 |
| 🔄 | 구현 중 - 현재 작업 진행 중 |
