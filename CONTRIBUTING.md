# 🤝 협업 가이드

## 브랜치 전략

### 메인 브랜치
- `main`: 배포 가능한 안정 버전
- `develop`: 개발 중인 기능들 통합

### 기능 브랜치 네이밍
```
feature/사용자명-기능명
fix/사용자명-버그명
docs/사용자명-문서명
```

**예시:**
- `feature/koyunseo-trading-dashboard`
- `feature/친구이름-binance-api`
- `fix/koyunseo-login-bug`

## 작업 프로세스

### 1. 새 기능 개발
```bash
# 최신 main 브랜치로 업데이트
git checkout main
git pull origin main

# 새 기능 브랜치 생성
git checkout -b feature/사용자명-기능명

# 작업 진행...

# 커밋 & 푸시
git add .
git commit -m "✨ 기능명: 상세 설명"
git push origin feature/사용자명-기능명
```

### 2. Pull Request 생성
1. GitHub에서 "Compare & pull request" 클릭
2. 제목: `✨ 기능명: 간단한 설명`
3. 설명: 변경사항, 테스트 방법 등 상세 기록
4. Reviewer에 팀원 지정
5. "Create pull request" 클릭

### 3. 코드 리뷰 & 머지
- 최소 1명의 승인 필요
- CI/CD 테스트 통과 확인
- Squash and merge 사용

## 커밋 메시지 규칙

### 커밋 타입
- `✨ feat`: 새 기능 추가
- `🐛 fix`: 버그 수정
- `📝 docs`: 문서 변경
- `🎨 style`: 코드 스타일 변경
- `♻️ refactor`: 코드 리팩토링
- `✅ test`: 테스트 추가/수정
- `🔧 chore`: 빌드 설정 등

### 예시
```
✨ feat: 바이낸스 API 실시간 시세 연동
🐛 fix: 로그인 시 토큰 만료 처리
📝 docs: README에 설치 가이드 추가
```

## 개발 환경 설정

### 프론트엔드 (React)
```bash
cd frontend
npm install
npm start  # http://localhost:3000
```

### 백엔드 (Django)
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py runserver  # http://localhost:8000
```

## 이슈 관리

### 이슈 생성
1. GitHub Issues 탭에서 "New issue"
2. 템플릿 사용:
   - 🐛 Bug Report
   - ✨ Feature Request
   - 📋 Task

### 이슈 라벨
- `bug`: 버그 관련
- `feature`: 새 기능
- `documentation`: 문서 작업
- `good first issue`: 초보자 적합
- `help wanted`: 도움 필요

## 코딩 컨벤션

### TypeScript/React
- ESLint + Prettier 사용
- 컴포넌트는 PascalCase
- 함수는 camelCase
- 상수는 UPPER_SNAKE_CASE

### Python/Django
- PEP 8 준수
- Black 포매터 사용
- 클래스는 PascalCase
- 함수는 snake_case

## 보안 주의사항

⚠️ **절대 커밋하면 안 되는 것들:**
- API 키 (바이낸스, 기타 서비스)
- 데이터베이스 비밀번호
- JWT Secret Key
- 개인정보

✅ **환경변수 사용:**
```bash
# .env 파일에 저장 (Git에 커밋 X)
BINANCE_API_KEY=your-api-key
BINANCE_API_SECRET=your-secret
```

## 도움이 필요할 때

1. **GitHub Issues**: 기능 관련 논의
2. **GitHub Discussions**: 일반적인 질문
3. **Slack/Discord**: 실시간 소통
4. **Code Review**: PR에서 코드 관련 논의
