# UI Registry

> 모든 UI 요소의 ID/Class → 구현 파일 매핑

## 사용법
- AI가 기능 구현 시 이 문서를 먼저 확인
- 구현 완료 후 Implementation 열 업데이트 필수

## 레지스트리

| ID/Class | Type | Description | Implementation | Status |
|----------|------|-------------|----------------|--------|
| `#example-btn` | button | 예시 버튼 (삭제 가능) | - | ❌ |

---

### 업데이트 예시
```
구현 전: | `#login-btn` | button | 로그인 버튼 | - | ❌ |
구현 후: | `#login-btn` | button | 로그인 버튼 | `auth.js:handleLogin()` | ✅ |
```
