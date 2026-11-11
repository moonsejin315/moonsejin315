# 문세진 (Moon Sejin)

수동으로 하던 운영 업무를 에이전트 파이프라인으로 옮기고, 규칙이 지켜졌는지 코드로 검증하는 구조를 만듭니다. 실제 계정과 데이터로 매일 운영합니다.

상명대학교 소프트웨어학과 졸업(2025.08) · 신입 AX(AI 전환·자동화) 직무 지원 중 · Seoul

---

## 대표 프로젝트: 청년모아모아 (2026.09 ~ 현재)

청년 정책이 흩어져 있고 신청 기한이 짧아 놓치기 쉽다는 문제에서 시작했습니다. 온통청년 오픈API를 가공하는 중계 API와 앱인토스 미니앱을 배포했고, 출시 후 이용자가 일 1~2명으로 줄어 유입이 병목이라 판단해 인스타그램 카드뉴스·릴스 운영을 에이전트 파이프라인으로 자동화했습니다.

- **구조:** 수집 → 제작 → 게시 → 측정 → 개선 루프를 에이전트 5개와 결정적 스크립트로 분리했습니다. 모델이 필요한 작업(기획·카피)은 로컬 예약 작업, 게시·지표 수집은 GitHub Actions에서 실행합니다.
- **검증:** 규칙 30개를 ID로 일원화하고, 하네스(harness)가 제작 산출물·게시 직전 상태·에이전트 프롬프트 변질을 점검합니다. pytest 40개를 GitHub Actions에서 자동 실행하며, 이 시험이 하네스의 실제 버그를 찾아냈습니다.
- **가드레일:** 표본 5건 미만이면 결론을 내지 않는 "판단 보류" 규칙, 게시 직전 점검 게이트, 사후 보류, 중복 게시 방지를 구현했습니다.
- **운영 콘솔:** Next.js(Vercel)로 게시 대기함·제안 승인·보류를 처리합니다. 배포판은 관리자 로그인 후에만 운영 기능이 열립니다.
- **역할:** 구현은 Claude Code로 수행했고, 기획·검수 기준·안전장치·운영은 직접 담당했습니다.
- **한계:** 성장 수치(팔로워 등)는 아직 성과로 말하지 않습니다. 이 프로젝트의 결과물은 측정 가능한 운영 루프와 소표본 오판 방지 장치입니다.

| 링크 | 설명 |
| --- | --- |
| [앱인토스 미니앱](https://tossminiapp.com/s/FI8TEU6k) | 청년 정책 모아보기 |
| [@youth.collect](https://www.instagram.com/youth.collect/) | 카드뉴스·릴스 운영 계정 |
| [운영 콘솔](https://youthcollect-ops.vercel.app) | 읽기 전용 공개 화면 (운영 기능은 관리자 로그인) |

운영 코드는 토큰 등 비밀을 다루므로 비공개 저장소에서 관리합니다.

---

## 경력

**페이타랩(패스오더) · 2026.01 ~ 2026.03**

- 점주 정보 수정 요청이 여러 팀을 거쳐 오래 걸리는 문제를 발견하고, 접수 → 알림 → 처리 → 완료 안내를 자동화했습니다(반응형 접수 웹, Google Sheets·Apps Script, 슬랙 알림, Playwright). 일 10건 내외를 담당자 직접 처리 없이 건당 평균 약 3분에 처리했습니다.
- 자동화 중 발생한 팝업 예외 오류를 과거 시도 기록에서 유형별로 찾아 규칙화해 해결했습니다.
- 점주별 성과 리포트 UI를 개발하고, Claude와 가중치 기반 프로모션 추천 규칙을 설계했으며, 열람·신청 추적과 슬랙 알림을 구축한 뒤 인수인계했습니다.

---

## 문제 해결 사례

- **국립중앙청소년수련원 업무 자동화: 90분 → 2분.** 담당자 인터뷰로 규칙을 정리하고, 반대 의견은 최소 버전 시연으로 설득했으며, 보안 제약은 USB 실행형으로 해결했습니다.
- **소도몰 매장 운영 재설계: 일매출 +27%, 회원 +21%.** "왜 안 들어오고 왜 망설일까"로 문제를 다시 정의하고, 바꾸고 바로 측정했습니다.
- **LH 지식산업센터 공실률 저감 제안: 71팀 중 결선.** 낯선 도메인에서 비교 기준부터 설계하고 QGIS로 시각화했습니다.

---

## 기술

- **AI·자동화:** Claude Code, MCP, Playwright, Google Apps Script, GitHub Actions
- **개발:** Python, Next.js·React, Vercel, pytest
- **데이터:** SQL(SQLD), Instagram Graph API, Tableau, Streamlit
- **협업 도구:** Slack, Notion

---

## 자격 · 교육

- 마케팅기획전문가 1급 (한국검정평가원, 2025.11)
- SQLD (K data, 2024.09)
- SK AI Dream Camp: 데이터 분석 및 ML 학습 (2025.05 ~ 2025.07)
- BDA(Big Data Analysis) 학회 10기: 지표설계 및 고객분석 (2025.03 ~ 2025.07)
- 2기 천안형 스타 디지털 인재육성 프로그램 (2024.04 ~ 2024.08)
- 네이버 부스트코스 Generative AI·Data Science (2024.07 ~ 2024.11)

학습 기록: [DataAnalysis](https://github.com/moonsejin315/DataAnalysis) · [Python](https://github.com/moonsejin315/Python) · [SQL](https://github.com/moonsejin315/SQL) · [Tableau](https://github.com/moonsejin315/Tableau) · [Indicator_Design_and_Customer_Analysis](https://github.com/moonsejin315/Indicator_Design_and_Customer_Analysis)

---

## 연락

[Email](mailto:moonsejin315@gmail.com) · [LinkedIn](https://www.linkedin.com/in/%EC%84%B8%EC%A7%84-%EB%AC%B8-9b91832b3/) · [Tableau Public](https://public.tableau.com/app/profile/sejin.moon/vizzes) · [Blog](https://moonsejin315.tistory.com/)
