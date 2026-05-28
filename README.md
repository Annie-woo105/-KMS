# 🏡 KMS (Korea Migrant Services) — 이주노동자 거주 수요 예측 플랫폼

농번기 예측 × E-9 고용 현황 데이터 기반으로  
지역별 공공 거주시설 필요량을 시각화하는 정책 제안용 대시보드입니다.

## 📂 파일 구성

```
farmcare_dashboard/
├── app.py              ← 메인 Streamlit 앱
├── e9_data.csv         ← E-9 실제 데이터 (고용노동부, 2026년 1분기)
├── requirements.txt    ← 필요 패키지 목록
└── README.md
```

## 🚀 로컬 실행

```bash
pip install -r requirements.txt
streamlit run app.py
```

→ 브라우저에서 http://localhost:8501 자동 오픈

## 🌐 Streamlit Cloud 배포

1. GitHub에 이 폴더 전체 업로드
2. https://streamlit.io/cloud → New app
3. 저장소 선택 → app.py 지정 → Deploy

## 📊 데이터 출처

| 데이터 | 출처 | 비고 |
|--------|------|------|
| E-9 농축산 현황 | 고용노동부 공공데이터포털 | 2026년 1분기 실측값 내장 |
| 농작물 재배 시기 | 농촌진흥청 농사로 | 추정치 |
| 빈집 현황 | 국토교통부 빈집 실태조사 | 2023년 |
| 합법거주 추정 | 국가인권위·한국이민학회 | 추정치 |
