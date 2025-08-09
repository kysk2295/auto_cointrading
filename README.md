# 🚀 Crypto Trading Platform

바이낸스 API를 활용한 암호화폐 자동매매 플랫폼

## 📋 프로젝트 개요

실시간 암호화폐 시세 데이터를 기반으로 사용자 정의 전략을 통한 자동매매를 지원하는 웹 애플리케이션입니다.

## 🏗️ 기술 스택

### Frontend
- **React 18** + **TypeScript**
- **TailwindCSS v3** (반응형 디자인)
- **Zustand** (상태 관리)
- **React Query** (서버 상태 관리)
- **React Router DOM** (라우팅)
- **Recharts** (차트 시각화)

### Backend
- **Django** + **Django REST Framework**
- **PostgreSQL** (데이터베이스)
- **Celery** + **Redis** (비동기 작업)
- **Django Channels** (WebSocket)
- **JWT** (인증)
- **python-binance** (바이낸스 API)

## 🎯 주요 기능

### 1. 매매 화면
- ✅ 실시간 잔고 조회
- ✅ 수익/손실 모니터링
- ✅ 수수료 계산
- ✅ 프로그램 로그 표시
- ✅ 종목별 포지션 관리

### 2. 전략 설정 화면
- 🔄 3Commas 스타일 UI
- 🔄 실시간 차트 연동
- 🔄 드래그앤드롭 전략 빌더
- 🔄 백테스팅 기능

### 3. 백테스팅 화면
- 🔄 과거 데이터 기반 전략 검증
- 🔄 성과 분석 및 시각화
- 🔄 리스크 메트릭 계산

## 📱 반응형 디자인

모든 화면이 **모바일**, **태블릿**, **데스크톱**에서 완벽하게 작동합니다.

- **모바일**: 1열 레이아웃
- **태블릿**: 2열 레이아웃  
- **데스크톱**: 3열 레이아웃

## 🚀 로컬 개발 환경 설정

### 프론트엔드 실행
```bash
cd frontend
npm install
npm start
# http://localhost:3000
```

### 백엔드 실행
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\\Scripts\\activate
pip install -r requirements.txt
python manage.py runserver
# http://localhost:8000
```

### 환경변수 설정
```bash
# frontend/.env
REACT_APP_API_URL=http://localhost:8000/api
REACT_APP_WS_URL=ws://localhost:8000/ws

# backend/.env
SECRET_KEY=your-secret-key
DEBUG=True
BINANCE_API_KEY=your-binance-api-key
BINANCE_API_SECRET=your-binance-api-secret
```

## 📂 프로젝트 구조

```
money/
├── frontend/                 # React TypeScript 애플리케이션
│   ├── src/
│   │   ├── components/      # 재사용 가능한 컴포넌트
│   │   ├── pages/          # 페이지 컴포넌트
│   │   ├── hooks/          # 커스텀 훅
│   │   ├── services/       # API 호출 서비스
│   │   ├── types/          # TypeScript 타입 정의
│   │   ├── utils/          # 유틸리티 함수
│   │   └── store/          # 상태 관리 (Zustand)
│   └── package.json
├── backend/                 # Django 애플리케이션
│   ├── config/             # Django 설정
│   ├── apps/
│   │   ├── accounts/       # 사용자 관리
│   │   ├── trading/        # 트레이딩 로직
│   │   ├── strategies/     # 전략 관리
│   │   └── binance_api/    # 바이낸스 API 연동
│   └── requirements.txt
└── .cursor/                # Cursor Rules
```

## 🎨 디자인 시스템

### 색상 팔레트
```css
trading-dark: #0D1421        /* 배경 */
trading-dark-light: #161B22  /* 카드 배경 */
trading-gray: #21262D        /* 테두리 */
trading-blue: #58A6FF        /* 주요 색상 */
trading-green: #56D364       /* 수익 */
trading-red: #F85149         /* 손실 */
trading-yellow: #E3B341      /* 경고 */
```

## 📈 개발 로드맵

- [x] **Phase 1**: 프로젝트 초기 설정 및 환경 구축
- [ ] **Phase 2**: 백엔드 핵심 기능 개발
- [ ] **Phase 3**: 프론트엔드 UI 개발
- [ ] **Phase 4**: 트레이딩 엔진 개발
- [ ] **Phase 5**: 백테스팅 시스템 구현
- [ ] **Phase 6**: 배포 및 운영

## ⚠️ 주의사항

- 이 프로젝트는 **교육 목적**으로 개발되었습니다
- 실제 거래 시에는 **충분한 테스트**와 **리스크 관리**가 필요합니다
- 바이낸스 API 키는 **절대 공개하지 마세요**

## 📄 라이선스

MIT License

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request
