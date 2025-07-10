# 📝 Git 커밋 메시지 전략 가이드

## 📌 커밋 메시지 스타일

> 이 프로젝트에서는 [Conventional Commits](https://www.conventionalcommits.org/) 스타일을 기반으로 커밋 메시지를 작성합니다.

### ✅ 커밋 메시지 기본 형식

> <타입>: <간단한 설명>

**타입 첫 글자만 대문자로 해주시고 나머지는 소문자로 해주셔도 상관 없습니다.**

### 예시

> `Feat: feat login api`

## 🧩 커밋 타입 정의

| 타입 | 설명 |
|------|------|
| `Feat` | 새로운 기능 추가 |
| `Fix` | 버그 수정 |
| `Docs` | 문서 수정 (README, 주석 등) |
| `Style` | 코드 포맷팅, 세미콜론 누락 등 기능/로직에 영향 없는 변경 |
| `Refactor` | 코드 리팩토링 (기능 변경 없이 구조 개선) |
| `Perf` | 성능 개선 |
| `Test` | 테스트 코드 추가 및 수정 |
| `Build` | 빌드 관련 파일 수정 (예: package.json, webpack 설정 등) |
| `Ci` | CI 설정 수정 (GitHub Actions, Jenkins 등) |
| `Chore` | 기타 변경사항 (빌드 업무, 패키지 관리 등) |
| `Revert` | 이전 커밋 되돌리기 |