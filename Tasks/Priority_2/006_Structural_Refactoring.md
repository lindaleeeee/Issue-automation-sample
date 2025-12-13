# Task 006: 구조적 리팩토링 및 에러 처리 (Structural Refactoring)

> **관련 EPIC:** Refactoring
> **출처:** Improvement_Tasks_Issue.md (2단계)

## 🎯 목표
복잡한 컴포넌트를 분리하고, 전역적인 에러 처리 메커니즘을 도입하여 코드 유지보수성을 높입니다.

## ✅ 세부 할 일 (Sub-Tasks)

- [ ] **대형 컴포넌트 분리**
    - `LogInputScreen` 등 복잡도가 높은 화면을 작은 단위 컴포넌트로 분리
    - 예: `ChartSection`, `InputSection`, `HeaderSection` 등

- [ ] **매직 넘버 제거 및 상수화**
    - 코드 내 하드코딩된 값(시간, 색상 코드, 임계값 등)을 `Constants.kt` 또는 리소스 파일로 추출

- [ ] **Error Boundary / Exception Handling**
    - 전역 예외 처리 핸들러 구현 (Crash 방지)
    - UI 레벨에서의 에러 상태 표시 (Snackbar, Dialog) 통합

- [ ] **상태 관리 최적화**
    - ViewModel 내의 StateFlow/SharedFlow 사용 패턴 점검
    - 불필요한 상태 구독 최소화






