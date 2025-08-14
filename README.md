# 🚀 Crypto Trading Platform

바이낸스 API를 활용한 암호화폐 자동매매 플랫폼입니다.

## 🏗️ Architecture

- **Frontend**: React + TypeScript + TailwindCSS
- **Backend**: Django REST Framework
- **External API**: Binance API
- **Database**: PostgreSQL (recommended for production)

## ✨ Key Features

1. **매매 화면**: 실시간 잔고, 수익/손실, 수수료, 프로그램 로그 표시
2. **전략 세팅**: 3Commas 스타일 UI로 차트와 설정 창 제공
3. **백테스팅**: 과거 데이터로 전략 검증

## 🚀 Getting Started

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py runserver
```

## 📁 Project Structure

```
money/
├── frontend/                 # React TypeScript 애플리케이션
│   ├── src/
│   │   ├── components/      # 재사용 가능한 컴포넌트
│   │   ├── pages/          # 페이지 컴포넌트
│   │   │   ├── Trading/    # 매매 화면
│   │   │   ├── Strategy/   # 전략 세팅 화면
│   │   │   └── Backtest/   # 백테스팅 화면
│   │   ├── hooks/          # 커스텀 훅
│   │   ├── services/       # API 호출 서비스
│   │   ├── types/          # TypeScript 타입 정의
│   │   ├── utils/          # 유틸리티 함수
│   │   └── store/          # 상태 관리 (Zustand)
│   ├── public/
│   └── package.json
├── backend/                 # Django 애플리케이션
│   ├── config/             # Django 설정
│   ├── apps/
│   │   ├── accounts/       # 사용자 관리
│   │   ├── trading/        # 트레이딩 로직
│   │   ├── strategies/     # 전략 관리
│   │   └── binance_api/    # 바이낸스 API 연동
│   ├── requirements.txt
│   └── manage.py
└── docs/                   # 프로젝트 문서
```

## 🎨 UI Components

- **Trading Dashboard**: 실시간 트레이딩 모니터링
- **Strategy Builder**: 3Commas 스타일 전략 설정
- **Backtest Results**: 전략 성과 분석
- **Responsive Design**: 모바일/데스크톱 지원

## 🔧 Development Workflow

1. Backend API 개발 우선
2. Frontend 컴포넌트 개발
3. 바이낸스 API 연동
4. 실시간 데이터 처리
5. 전략 백테스팅 구현

## 📝 License

MIT License

## 🤝 Contributing

프로젝트에 기여하고 싶으시다면 CONTRIBUTING.md를 참고해주세요.
