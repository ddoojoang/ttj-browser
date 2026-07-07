# Coding Conventions

## 함수형 프로그래밍 핵심 원칙

**목표**: 함수의 순수성/불변성 보장, 단방향 데이터 흐름

### 10가지 황금 규칙

1. **함수는 작고 단단하게** - 15줄 이내 권장
2. **input 타입 strict 검증** - TypeScript + Runtime 검증
3. **JS 기본 연산 믿지 마라** - 명시적 타입 체크
4. **공통 컨텍스트 사용 금지** - 모든 의존성은 인자로
5. **동일 input → 동일 output** - 순수 함수
6. **상태 변경 로직 분리** - 커스텀 훅 내부 로직 분리
7. **내부 연산은 작은 순수 함수로 구성**
8. **비동기 로직 분리** - 동기/비동기 경계 명확히
9. **함수 호출 트리 기록** - docs/guide.md에 필수
10. **UI 이벤트 플로우 기록** - 버튼 클릭 → 전체 프로세스

### 개발 순서

1. 데이터 타입 정의 (CRUD 구조화)
2. 함수 이름 미리 선언 (input → output 주석)
3. 스코프/도메인 정의
4. 개발 시작

### 절차지향 vs 선언형

| 방식 | 특징 | 예시 |
|------|------|------|
| ❌ 절차지향 | 상태 변경, "어떻게(How)" | for 루프, 변수 재할당 |
| ✅ 선언형 | 불변성, "무엇을(What)" | map/filter/reduce |

### 폴링 패턴 (권장)

```javascript
// ✅ 권장: 폴링 방식
const startTime = Date.now();
while ((Date.now() - startTime) < TIMEOUT) {
  const result = await checkCondition();
  if (result) break;
  await sleep(POLLING_INTERVAL);
}

// ❌ 금지: 고정 setTimeout
setTimeout(() => { /* 조건 미확인 */ }, 3000);
```
