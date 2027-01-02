<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/v2/hero-m-dark.svg">
<source media="(max-width: 600px)" srcset="assets/v2/hero-m.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/v2/hero-dark.svg">
<img src="assets/v2/hero.svg" alt="문세진 · AX / 업무 자동화. 반복 업무에서 진짜 문제를 찾고, 전후를 측정하고, AI와 함께 만듭니다." width="100%">
</picture>

AI의 결과는 코드와 처음 보는 데이터로 확인하고, 확인하지 못한 효과는 확인하지 못했다고 적습니다.

<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/v2/metrics-m-dark.svg">
<source media="(max-width: 600px)" srcset="assets/v2/metrics-m.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/v2/metrics-dark.svg">
<img src="assets/v2/metrics.svg" alt="지식 검색 정답 9→14개, 공지 대조 6분32초→5초, 점주 정보 수정 60분→약 3분, 수련원 90분→2분" width="100%">
</picture>

[프로젝트](#프로젝트) · [일하는 방식](#일하는-방식) · [도구](#도구) · [연락](#연락)

## 프로젝트

### 사내 지식 검색 도구 PoC
<sub>미래내일 일경험 협업 기업 · 2026.12 ~ 2027.01(예정) · 현업 사용 예정 · <a href="https://github.com/moonsejin315/local-knowledge-search">설계 기록과 코드</a></sub>

<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/v2/search-m-dark.svg">
<source media="(max-width: 600px)" srcset="assets/v2/search-m.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/v2/search-dark.svg">
<img src="assets/v2/search.svg" alt="문제에서 결과까지" width="100%">
</picture>

- **문제** 슬랙·노션·문서에 흩어진 팀 정보를 찾다가 포기하는 일이 있었습니다.
- **판단** 단어 자동 치환 방식은 찾은 정답이 40문항 중 20개에서 15개로 줄어 버리고, 뜻이 비슷한 글은 "참고"로만 보여 줍니다.
- **결과** 자체 실측 15문항에서 정답 9개 → 14개, 정답 1건당 1분 29초 → 38초

### 게시 전 공지 대조 검수 도구 PoC
<sub>미래내일 일경험 협업 기업 · 2026.12 ~ 2027.01(예정) · 현업 사용 예정</sub>

<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/v2/notice-m-dark.svg">
<source media="(max-width: 600px)" srcset="assets/v2/notice-m.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/v2/notice-dark.svg">
<img src="assets/v2/notice.svg" alt="문제에서 결과까지" width="100%">
</picture>

- **문제** 원본과 초안의 일시·가격·링크를 눈으로 대조했습니다.
- **판단** 판정에는 AI 없이 규칙만 씁니다. 규칙을 보강해도 한계가 있어, 공지를 쓰는 형식을 정해진 3줄로 바꿨습니다.
- **결과** 표로 정리된 공지 15건 대조 6분 32초 → 5초(1회 측정, 오류 재확인 시간 제외). 처음 보는 시험 공지 30건 중 29건 판정 일치

### 점주 정보 수정 자동화
<sub>페이타랩(패스오더) · 2026.01 ~ 2026.03 · 경력</sub>

<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/v2/store-m-dark.svg">
<source media="(max-width: 600px)" srcset="assets/v2/store-m.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/v2/store-dark.svg">
<img src="assets/v2/store.svg" alt="문제에서 결과까지" width="100%">
</picture>

- **문제** 여러 팀을 거치는 수정 요청에 하루 60분이 걸렸고, 사내에서 이미 불편으로 언급되던 업무였습니다.
- **해결** 접수 → 알림 → 처리 → 완료 안내를 한 흐름으로 잇고, 예외 오류는 과거 기록을 유형별로 나눠 규칙으로 만들었습니다.
- **결과** 하루 10건 내외 자동 처리, 하루 60분 → 약 3분의 확인

### 분반 배치 · 역량 평가 자동화
<sub>국립중앙청소년수련원 · 2024.04 ~ 2024.08 · 팀 프로젝트, 코딩과 알고리즘 설계</sub>

<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/v2/class-m-dark.svg">
<source media="(max-width: 600px)" srcset="assets/v2/class-m.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/v2/class-dark.svg">
<img src="assets/v2/class.svg" alt="문제에서 결과까지" width="100%">
</picture>

- **문제** 희망 프로그램을 하나만 받아, 배정이 막히면 직원이 일일이 조정했습니다.
- **해결** 1·2·3지망과 친구 관계를 받도록 접수 방식부터 바꿨습니다. 보안 환경이라 USB 설치형으로 만들었고, 반대 의견은 최소 기능 시연으로 설득했습니다.
- **결과** 두 업무 90분 → 2분

### 청년모아모아
<sub>개인 프로젝트 · 2026.09 ~ 현재 · 게시 일시 중지 · <a href="https://tossminiapp.com/s/FI8TEU6k">앱인토스 미니앱</a> · <a href="https://www.instagram.com/youth.collect/">@youth.collect</a></sub>

<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/v2/youth-m-dark.svg">
<source media="(max-width: 600px)" srcset="assets/v2/youth-m.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/v2/youth-dark.svg">
<img src="assets/v2/youth.svg" alt="수집, 제작, 게시, 측정, 개선" width="100%">
</picture>

- **문제** 청년 정책 미니앱을 출시했지만 이용자가 하루 1~2명으로 줄었습니다.
- **해결** 기능보다 유입이 먼저라고 보고 인스타그램 제작·게시·측정을 자동화했습니다. 구현은 Claude Code로 수행했고 기획·검수 기준·안전장치·운영을 맡았습니다.
- **결과** 도달 중앙값(카드뉴스 9, 21건 / 릴스 109, 5건)을 보고 릴스로 바꿨습니다. 표본이 작아 우열은 확정하지 않았고, 앱 유입 증가는 확인하지 못했습니다.

### 팀 Slack 요약 · 할 일 알림 봇
<sub>사이드 프로젝트 · 2026.12</sub>

<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/v2/slack-m-dark.svg">
<source media="(max-width: 600px)" srcset="assets/v2/slack-m.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/v2/slack-dark.svg">
<img src="assets/v2/slack.svg" alt="대화, 요약, 근거 확인, 알림" width="100%">
</picture>

- **문제** 팀 대화에 할 일과 마감이 묻혔습니다.
- **해결** AI가 대화에 없는 내용을 지어내, 근거 메시지 번호를 요구하고 실제로 있는 번호만 링크로 보여 줍니다.
- **결과** 팀원도 만들 수 있는 가이드와 템플릿을 공유했습니다. 팀 봇은 이틀 운영 후 중단했고 지금은 개인용으로 씁니다.

## 일하는 방식

<table>
<tr><th align="left">원칙</th><th align="left">실제로 한 것</th></tr>
<tr><td><b>원인 파악 후 해결합니다</b></td><td>분반 배치가 막히는 이유를 담당자 인터뷰로 찾아, 프로그램보다 접수 방식(1·2·3지망)부터 바꿨습니다.</td></tr>
<tr><td><b>개선 전후를 측정합니다</b></td><td>같은 15문항을 직접 검색과 도구 검색으로 나눠 측정했습니다. 추정 절감 시간이 가정보다 작게 나온 것도 그대로 적었습니다.</td></tr>
<tr><td><b>AI 결과를 검증합니다</b></td><td>과제용 테스트가 만점이었지만 질문이 원문 단어를 그대로 써서, 처음 보는 문서로 다시 시험해 17문항 중 10개임을 확인했습니다.</td></tr>
<tr><td><b>AI와 규칙의 역할을 분리합니다</b></td><td>누가 돌려도 같아야 하는 공지 검수는 규칙으로만 판정하고, AI 요약은 근거 번호를 코드로 확인합니다.</td></tr>
<tr><td><b>효과 없는 방식은 폐기합니다</b></td><td>단어 자동 치환 방식은 찾은 정답이 20개에서 15개로 줄어 폐기했습니다.</td></tr>
<tr><td><b>재사용할 수 있게 공유합니다</b></td><td>코딩 경험이 적은 팀원도 따라 만들 수 있는 봇 가이드와 템플릿을 공유했습니다.</td></tr>
</table>

## 도구

<table>
<tr><th align="left">분야</th><th align="left">도구</th><th align="left">어디에 썼나</th></tr>
<tr><td>🤖 <b>AI 에이전트 · LLM</b></td><td><img src="https://img.shields.io/badge/Claude%20Code-312E81?style=flat-square&logo=claude&logoColor=white" alt="Claude Code"> <img src="https://img.shields.io/badge/Antigravity-312E81?style=flat-square" alt="Antigravity"> <img src="https://img.shields.io/badge/Orca-312E81?style=flat-square" alt="Orca"> <img src="https://img.shields.io/badge/MCP-312E81?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"> <img src="https://img.shields.io/badge/Gemini%20API-312E81?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API"> <img src="https://img.shields.io/badge/Ollama-312E81?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"></td><td>에이전트 개발·운영, Slack 봇 요약, PC 안에서 돌리는 검색, 지식베이스 업무 내용을 허브에 올리기(Antigravity), 여러 에이전트로 코딩(Orca)</td></tr>
<tr><td>⚙️ <b>업무 자동화</b></td><td><img src="https://img.shields.io/badge/Apps%20Script-312E81?style=flat-square&logo=googleappsscript&logoColor=white" alt="Apps Script"> <img src="https://img.shields.io/badge/Playwright-312E81?style=flat-square" alt="Playwright"> <img src="https://img.shields.io/badge/Slack%20API-312E81?style=flat-square" alt="Slack API"></td><td>점주 정보 수정 접수·처리·알림, 팀 알림 봇</td></tr>
<tr><td>🖥️ <b>프론트엔드</b></td><td><img src="https://img.shields.io/badge/TypeScript-312E81?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/JavaScript-312E81?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript"> <img src="https://img.shields.io/badge/Next.js-312E81?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/React-312E81?style=flat-square&logo=react&logoColor=white" alt="React"></td><td>청년모아모아 웹과 운영 콘솔</td></tr>
<tr><td>🗄️ <b>백엔드 · 저장</b></td><td><img src="https://img.shields.io/badge/Python-312E81?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/REST%20API-312E81?style=flat-square" alt="REST API"> <img src="https://img.shields.io/badge/SQLite-312E81?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"></td><td>중계 API, 지식 검색 도구와 색인</td></tr>
<tr><td>🚀 <b>배포 · 테스트</b></td><td><img src="https://img.shields.io/badge/Vercel-312E81?style=flat-square&logo=vercel&logoColor=white" alt="Vercel"> <img src="https://img.shields.io/badge/Cloudflare-312E81?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare"> <img src="https://img.shields.io/badge/GitHub%20Actions-312E81?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/pytest-312E81?style=flat-square&logo=pytest&logoColor=white" alt="pytest"></td><td>배포, 예약 실행, 자동 테스트</td></tr>
<tr><td>📊 <b>데이터 분석</b></td><td><img src="https://img.shields.io/badge/SQL-312E81?style=flat-square" alt="SQL"> <img src="https://img.shields.io/badge/pandas-312E81?style=flat-square&logo=pandas&logoColor=white" alt="pandas"> <img src="https://img.shields.io/badge/Tableau-312E81?style=flat-square" alt="Tableau"> <img src="https://img.shields.io/badge/Streamlit-312E81?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"> <img src="https://img.shields.io/badge/QGIS-312E81?style=flat-square&logo=qgis&logoColor=white" alt="QGIS"></td><td>공실률·상관관계 분석, 지표 설계, 시각화 (SQLD)</td></tr>
<tr><td>🤝 <b>협업</b></td><td><img src="https://img.shields.io/badge/Slack-312E81?style=flat-square" alt="Slack"> <img src="https://img.shields.io/badge/Notion-312E81?style=flat-square&logo=notion&logoColor=white" alt="Notion"></td><td>팀 소통과 문서 정리</td></tr>
</table>

## 연락

<p>
<a href="mailto:moonsejin315@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a>
<a href="https://www.linkedin.com/in/%EC%84%B8%EC%A7%84-%EB%AC%B8-9b91832b3/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
<a href="https://public.tableau.com/app/profile/sejin.moon/vizzes"><img src="https://img.shields.io/badge/Tableau%20Public-006F8E?style=for-the-badge" alt="Tableau Public"></a>
<a href="https://moonsejin315.tistory.com/"><img src="https://img.shields.io/badge/Blog-FF5A4A?style=for-the-badge&logo=tistory&logoColor=white" alt="Blog"></a>
</p>

<details>
<summary><code>cat background.md</code> &nbsp;<b>학력 · 자격 · 활동</b></summary>
<br>

- 상명대학교 소프트웨어학과 졸업 (2020.03 ~ 2025.08)
- 미래내일 일경험 프로젝트: 협업 기업 자동화 워크플로우 (2026.12 ~ 2027.01 예정)
- 마케팅기획전문가 1급 · 한국검정평가원 (2025.11.25)
- SQLD · 한국데이터산업진흥원 (2024.09.28)
- SK AI Dream Camp: 데이터 분석 및 ML 학습 (2025.05 ~ 2025.07)
- BDA (Big Data Analysis): 지표 설계 및 고객 분석 (2025.03 ~ 2025.07)
- 천안형 스타 디지털 인재육성 프로그램 2기: 국립중앙청소년수련원 학생 분반 배치 및 역량 평가 업무 자동화 프로그램 제작 (2024.04 ~ 2024.08)
- 네이버 부스트코스 〈Generative AI〉: 생성형 AI 활용 프롬프트 학습 및 창작 (2024.10 ~ 2024.11)
- 네이버 부스트코스 〈Data Science〉: 데이터 분석 라이브러리, 파이썬, 머신러닝 학습 (2024.07 ~ 2024.08)
- LH 지식산업센터 공실률 저감 제안: 71팀 중 결선, QGIS 시각화

</details>

<details>
<summary><code>ls ~/study</code> &nbsp;<b>학습 기록 저장소</b></summary>
<br>

- [`DataAnalysis/`](https://github.com/moonsejin315/DataAnalysis)
- [`Python/`](https://github.com/moonsejin315/Python)
- [`SQL/`](https://github.com/moonsejin315/SQL)
- [`Tableau/`](https://github.com/moonsejin315/Tableau)
- [`Indicator_Design_and_Customer_Analysis/`](https://github.com/moonsejin315/Indicator_Design_and_Customer_Analysis)

</details>

<br>


