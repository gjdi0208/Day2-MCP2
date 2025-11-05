# GitHub 자동화 이슈 시스템

이 프로젝트는 GitHub Issues와 Pull Requests를 자동으로 분류하고 관리하는 시스템입니다.

## 🚀 주요 기능

### 자동화된 이슈 관리
- **자동 라벨링**: 이슈 내용을 분석하여 적절한 라벨 자동 할당
- **우선순위 분류**: 이슈의 심각도에 따른 자동 우선순위 설정
- **팀 자동 할당**: 이슈 유형에 따른 적절한 팀원 자동 할당
- **알림 시스템**: 중요 이슈에 대한 즉시 알림

### 이슈 템플릿
- **일반 버그 리포트**: 표준화된 버그 신고 양식
- **로그인 500 에러**: 로그인 관련 서버 에러 전용 템플릿

### Pull Request 관리
- **표준화된 PR 템플릿**: 일관된 PR 작성을 위한 가이드라인
- **자동 검토 체크리스트**: 코드 리뷰 품질 향상

## 📁 프로젝트 구조

```
.github/
├── ISSUE_TEMPLATE/
│   ├── bug_report.md           # 일반 버그 리포트 템플릿
│   └── bug_login_500.md        # 로그인 500 에러 전용 템플릿
├── workflows/
│   └── issue_classifier.yml    # 이슈 자동 분류 워크플로우
└── PULL_REQUEST_TEMPLATE.md    # PR 템플릿
```

## 🔧 설정 및 사용법

### 1. 저장소 설정
이 템플릿을 GitHub 저장소에 추가하면 자동으로 활성화됩니다.

### 2. 팀원 할당 설정
`issue_classifier.yml` 파일에서 실제 GitHub 사용자명으로 업데이트하세요:

```yaml
# 예시: 실제 GitHub 사용자명으로 변경
assignees.push('john-doe', 'jane-smith');
```

### 3. 라벨 설정
저장소에 다음 라벨들을 미리 생성해주세요:

#### 우선순위 라벨
- `priority-critical` (빨간색)
- `priority-high` (주황색)
- `priority-medium` (노란색)
- `priority-low` (초록색)

#### 팀/분야 라벨
- `authentication` (파란색)
- `backend` (보라색)
- `frontend` (하늘색)
- `devops` (회색)
- `needs-triage` (핑크색)

#### 상태 라벨
- `needs-backend-review`
- `needs-immediate-attention`
- `server-error`

## 🤖 자동화 워크플로우 상세

### 이슈 분류 규칙

1. **로그인 관련 이슈**
   - 제목이나 내용에 "login" 포함시 `authentication` 라벨 추가
   - "500" 에러 포함시 `server-error`, `priority-high` 라벨 추가

2. **우선순위 자동 할당**
   - Critical: "system down", "data loss" 키워드
   - High: "major feature", "login" 키워드  
   - Medium: "minor feature" 키워드
   - Low: "cosmetic" 키워드

3. **팀 자동 할당**
   - Backend: login, server-error, api, database 라벨
   - Frontend: ui, frontend, css, javascript 라벨
   - DevOps: deployment, infrastructure, ci/cd 라벨

### 알림 시스템
- Critical/High 우선순위 이슈 발생시 자동 댓글 추가
- Slack 알림 연동 가능 (설정 필요)

## 📝 이슈 작성 가이드

### 일반 버그 리포트 사용시
1. GitHub에서 "New Issue" 클릭
2. "Bug Report" 템플릿 선택
3. 모든 섹션 상세히 작성
4. 심각도와 우선순위 체크박스 선택

### 로그인 500 에러 신고시
1. "Login 500 Error Bug Report" 템플릿 선택
2. 에러 발생 시간과 상황 상세 기록
3. 브라우저/네트워크 정보 포함
4. 시도한 해결방법 기록

## 🔄 PR 작성 가이드

1. 브랜치에서 작업 완료 후 PR 생성
2. 자동 생성되는 템플릿의 모든 섹션 작성
3. 체크리스트 항목 확인
4. 적절한 리뷰어 할당

## 🛠️ 커스터마이징

### 추가 이슈 템플릿 생성
`.github/ISSUE_TEMPLATE/` 폴더에 새 마크다운 파일 추가:

```markdown
---
name: Feature Request
about: Suggest an idea for this project
title: '[FEATURE] '
labels: ['enhancement']
assignees: ''
---
```

### 워크플로우 수정
`issue_classifier.yml`에서 다음 사항들을 수정할 수 있습니다:
- 키워드 기반 분류 규칙
- 자동 할당 로직
- 알림 메시지 내용
- 외부 시스템 연동 (Slack, Jira 등)

## 📊 모니터링 및 분석

### GitHub Insights 활용
- Issues 탭에서 라벨별 통계 확인
- 자동화 효과 측정
- 팀별 작업량 분석

### 개선 포인트
- 라벨 분류 정확도 모니터링
- 자동 할당 적절성 검토
- 템플릿 사용률 분석

## 🤝 기여하기

1. 이슈 템플릿 개선 제안
2. 자동화 로직 최적화
3. 새로운 워크플로우 아이디어
4. 문서 개선

## 📞 지원

- 이슈 시스템 사용 중 문제 발생시 새 이슈 생성
- 워크플로우 오류시 Repository 관리자에게 연락
- 기능 개선 제안은 Feature Request 이슈로 등록

---

**참고**: 이 시스템은 GitHub Actions를 사용하므로 Actions가 활성화되어 있어야 정상 작동합니다.