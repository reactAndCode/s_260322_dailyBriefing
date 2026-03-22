# 📈 데일리 주식 시장 브리핑 (Daily Briefing)

매일 주요 글로벌 주식 지수, 금/은 원자재, 환율 정보를 정리하여 지정된 이메일로 HTML 브리핑 리포트를 자동 전송하는 서비스입니다.

## 🚀 주요 기능
- **통합 데이터 수집**: `yfinance`를 활용하여 국내외 증시, 환율, 원자재 데이터를 수집합니다.
- **보고서 자동 생성**: `Jinja2` 템플릿 엔진을 사용하여 가독성 높은 HTML 리포트를 렌더링합니다.
  - 상승(빨간색, ▲) 및 하락(파란색, ▼) 조건부 서식 적용.
- **이메일 발송 자동화**: `smtplib`와 Python MIME 모듈을 이용해 Gmail SMTP 서버를 거쳐 자동으로 메일을 발송합니다.
- **GitHub Actions 스케줄링**: 매 평일 오전 10시(KST)에 자동으로 스크립트를 실행합니다.

## 🛠 기술 스택
- **Language**: Python 3.10+
- **Libraries**:
  - `yfinance`: 금융 데이터 조회
  - `jinja2`: HTML 템플릿 렌더링
  - `pandas`: 시계열 데이터 처리
- **Automation**: GitHub Actions

## ⚙️ 설정 방법 (Environment Variables)
GitHub Actions의 `Secrets` 또는 로컬 환경 변수에 다음 정보를 등록해야 이메일 기능이 활성화됩니다.
- `SENDER_EMAIL`: 보내는 사람 Gmail 주소
- `SENDER_PASSWORD`: Gmail 앱 비밀번호 (App Password)
- `RECEIVER_EMAIL`: 보고서를 받을 이메일 주소

## 📁 폴더 구조
- `src/main.py`: 메인 데이터 수집 및 발송 로직
- `template/`: HTML 이메일 템플릿
- `output/`: 생성된 HTML 리포트 저장 폴더
- `docs/`: 프로젝트 요구사항 및 설계 문서

## 📅 실행 방법
```bash
# 의존성 설치
pip install -r requirements.txt

# 스크립트 실행 (오늘 기준)
python src/main.py

# 특정 날짜 기준 실행
python src/main.py 2026-03-20
```

---
MIT License 저작권 정보를 포함하고 있습니다.
