<div align="center">

<p>
<picture><source media="(max-width: 600px)" srcset="assets/hero-mobile.svg"><img src="assets/hero.svg" alt="문세진 MOON SEJIN. AI 에이전트 · 업무 자동화. AI 에이전트에게 목표와 완료 조건을 맡기고, 결과를 검증해 서비스로 배포·운영합니다." width="100%"></picture>
</p>

<p>
  <a href="#user-content-capabilities-할-수-있는-것"><code>~/capabilities</code></a> &nbsp;
  <a href="#user-content-how-i-work-일하는-방식"><code>~/how-i-work</code></a> &nbsp;
  <a href="#user-content-builds-만든-것"><code>~/builds</code></a> &nbsp;
  <a href="#user-content-stack-도구"><code>~/stack</code></a> &nbsp;
  <a href="#user-content-contact-연락"><code>~/contact</code></a> &nbsp;
</p>

</div>

<br>

## <code>~/capabilities</code> 할 수 있는 것

<p>
<a href="#user-content-builds-만든-것"><picture><source media="(max-width: 600px)" srcset="assets/capabilities-mobile.svg"><img src="assets/capabilities.svg" alt="에이전트 설계·운영: 5 개 에이전트. 제작·게시·수집·분석·콘솔로 역할 분리, AI가 할 일과 결정적 스크립트를 구분 / 검증 자동화: 32 개 규칙. 규칙 ID별로 코드·사람 검수를 구분, pytest 160+ 를 push마다 자동 실행 / 업무 자동화: 90→2 분. 수련원 반복 업무 자동화, 점주 정보 수정: 60분 → 하루 확인 3분 / 배포·운영: 4 개 구성. 웹 · 중계 API · 미니앱 · 운영 콘솔, 컴퓨터가 꺼져 있어도 클라우드에서 실행 / 데이터·측정: 3h 마다 수집. 게시물 지표를 모아 개선안 제안, 표본 5건 미만이면 판단 보류 / 문제 정의·설득: 71 팀 중 결선. 담당자 인터뷰로 규칙부터 정리, 반대 의견은 최소 버전 시연으로 설득" width="100%"></picture>
</p>

<br>

## <code>~/how-i-work</code> 일하는 방식

<p>
<a href="#user-content-builds-만든-것"><picture><source media="(max-width: 600px)" srcset="assets/workflow-mobile.svg"><img src="assets/workflow.svg" alt="일하는 방식: 목표·완료 조건, 에이전트 위임, 코드로 검증, 사람 판단, 배포·측정 후 반복" width="100%"></picture>
</p>

| 원칙 | 실제로 한 것 |
|---|---|
| **AI와 스크립트를 나눕니다** | 판단이 필요한 기획·카피는 AI, 게시·수집처럼 결과가 정해진 일은 코드 |
| **규칙은 코드로 확인합니다** | 규칙에 ID를 붙이고, 자동 검사할 수 있는 항목은 하네스가 점검 |
| **AI가 만든 숫자는 대조합니다** | 릴스의 숫자를 코드가 원문과 비교 |
| **모르면 결론 내지 않습니다** | 표본 5건 미만은 "판단 보류" |
| **되돌릴 수 있는 곳에 사람을 둡니다** | 게시 보류, 개선 제안 승인 |

<br>

## <code>~/builds</code> 만든 것

### <code>01</code> 청년모아모아 · 에이전트 운영 파이프라인

흩어진 청년 정책을 모아 콘텐츠로 만들고, 측정해서 다시 고치는 루프입니다. 웹 · 중계 API · 앱인토스 미니앱 · 운영 콘솔로 구성했습니다. <sub>(2026.09 ~ 현재)</sub><br><sub>⏸ 게시 자동화는 잠시 멈춘 상태이며, 지표 수집은 계속 실행 중입니다.</sub>

<p>
<a href="https://www.instagram.com/youth.collect/"><picture><source media="(max-width: 600px)" srcset="assets/pipeline-mobile.svg"><img src="assets/pipeline.svg" alt="청년모아모아 루프: 수집, 제작, 게시, 측정, 개선 후 반복" width="100%"></picture>
</p>

- **분리** — 에이전트 5개와 결정적 스크립트. 기획·카피는 로컬 예약 작업의 AI, 게시·지표 수집은 GitHub Actions가 맡아 추가 API 결제 없이 동작하도록 설계
- **검증** — 규칙 32개를 ID로 일원화(AGENTS.md). 자동 검사가 가능한 항목은 하네스(harness.py)가, 나머지는 사람이 검수
- **발견** — 첫 테스트 40개를 작성하며 하네스의 실제 버그(비밀 패턴 발견 시 예외로 중단)를 찾아 수정
- **안전** — 게시 전 콘솔에서 미리 보고 보류, 표본 5건 미만이면 결론 보류
- **배운 점** — 도달 중앙값(카드뉴스 9, 릴스 109)을 보고 릴스 중심으로 전환. 표본이 작아 우열은 확정하지 않았고, 앱 유입 증가는 아직 확인하지 못함

<sub><code>Python</code> <code>Next.js</code> <code>GitHub Actions</code> <code>pytest</code> <code>Instagram Graph API</code> <code>OpenAPI</code></sub>

<p>
<a href="https://tossminiapp.com/s/FI8TEU6k"><img src="https://img.shields.io/badge/%EC%95%B1%EC%9D%B8%ED%86%A0%EC%8A%A4%20%EB%AF%B8%EB%8B%88%EC%95%B1-0064FF?style=for-the-badge" alt="앱인토스 미니앱"></a>
<a href="https://www.instagram.com/youth.collect/"><img src="https://img.shields.io/badge/%40youth.collect-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="@youth.collect"></a>
</p>

<sub>🔒 운영 코드는 토큰 등 비밀을 다루므로 비공개 저장소에서 관리합니다. 구현은 Claude Code로 수행했고, 기획·검수 기준·안전장치·운영은 직접 담당했습니다.</sub>

<br>

### <code>02</code> 사내 지식 검색 도구 PoC · 미래내일 일경험 협업 기업

슬랙·노션·문서에 흩어진 팀 정보를 PC 안에서 찾아, 답이 적힌 원문과 출처를 보여 줍니다. <sub>(2026.12 ~ 2027.01 예정, 현업 사용 예정)</sub>

- **결과** — 자체 실측 15문항에서 정답 9개 → 14개, 정답 1건당 1분 29초 → 38초
- **판단** — 단어 자동 치환은 정답이 20개 → 15개(40문항)로 줄어 폐기하고, 로컬 임베딩은 "참고"로만 표시
- **안전** — 근거가 없으면 "근거 문서 없음". 검색과 요약은 PC 안의 로컬 모델로 처리
- **한계** — 추정 절감 시간은 주 약 17분으로 목표보다 작았고, 바꿔 말한 질문에는 아직 약함

<sub><code>Python</code> <code>SQLite</code> <code>Ollama</code></sub>

<sub>🔒 협업 기업명과 실제 데이터는 제외했습니다. 요구사항 정의·설계 판단·검증은 직접 했고, 구현은 AI 코딩 도구와 협업했습니다.</sub>

<sub>📄 <a href="https://github.com/moonsejin315/local-knowledge-search">설계와 문제 해결 기록</a></sub>

<br>

### <code>03</code> 점주 정보 수정 자동화 · 페이타랩(패스오더)

여러 팀을 거치던 점주 정보 수정 요청을 접수 → 알림 → 처리 → 완료 안내로 자동화했습니다. <sub>(2026.01 ~ 2026.03, 경력)</sub>

- **결과** — 일 10건 내외를 자동 처리. 기존 60분 → 수정된 부분만 확인하는 하루 약 3분
- **예외 처리** — 팝업 예외 오류를 과거 시도 기록에서 유형별로 찾아 규칙화
- **확장** — 점주별 성과 리포트 UI, 가중치 기반 프로모션 추천 규칙, 열람·신청 추적과 슬랙 알림 구축 후 인수인계

<sub><code>Google Apps Script</code> <code>Google Sheets</code> <code>Playwright</code> <code>Slack API</code></sub>

<br>

### <code>04</code> 수련원 업무 자동화 · 국립중앙청소년수련원

학생 분반 배치와 역량 평가에 걸리던 반복 업무를 프로그램으로 만들었습니다. <sub>(2024.04 ~ 2024.08)</sub>

- **결과** — 90분 → 2분
- **설득** — 도입 반대 의견은 최소 기능 버전을 직접 시연해 설득
- **제약** — 보안 제약은 USB 실행형으로 해결

<sub><code>업무 자동화</code> <code>요구사항 인터뷰</code> <code>최소 기능 시연</code></sub>

<br>

## <code>~/stack</code> 도구

<table>
  <tr>
    <td width="130"><code>ai/</code><br><b>AI · 자동화</b></td>
    <td><img src="https://img.shields.io/badge/Claude%20Code-17253F?style=flat-square&logo=claude&logoColor=5EEAD4" alt="Claude Code"> <img src="https://img.shields.io/badge/MCP-17253F?style=flat-square&logo=modelcontextprotocol&logoColor=5EEAD4" alt="MCP"> <img src="https://img.shields.io/badge/Playwright-17253F?style=flat-square" alt="Playwright"> <img src="https://img.shields.io/badge/Google%20Apps%20Script-17253F?style=flat-square&logo=googleappsscript&logoColor=5EEAD4" alt="Google Apps Script"> <img src="https://img.shields.io/badge/GitHub%20Actions-17253F?style=flat-square&logo=githubactions&logoColor=5EEAD4" alt="GitHub Actions"> <img src="https://img.shields.io/badge/pytest-17253F?style=flat-square&logo=pytest&logoColor=5EEAD4" alt="pytest"></td>
  </tr>
  <tr>
    <td width="130"><code>dev/</code><br><b>개발</b></td>
    <td><img src="https://img.shields.io/badge/Python-17253F?style=flat-square&logo=python&logoColor=5EEAD4" alt="Python"> <img src="https://img.shields.io/badge/TypeScript-17253F?style=flat-square&logo=typescript&logoColor=5EEAD4" alt="TypeScript"> <img src="https://img.shields.io/badge/JavaScript-17253F?style=flat-square&logo=javascript&logoColor=5EEAD4" alt="JavaScript"> <img src="https://img.shields.io/badge/Next.js%20%C2%B7%20React-17253F?style=flat-square&logo=nextdotjs&logoColor=5EEAD4" alt="Next.js · React"> <img src="https://img.shields.io/badge/Vercel-17253F?style=flat-square&logo=vercel&logoColor=5EEAD4" alt="Vercel"> <img src="https://img.shields.io/badge/REST%20API%20%C2%B7%20OpenAPI-17253F?style=flat-square&logo=openapiinitiative&logoColor=5EEAD4" alt="REST API · OpenAPI"> <img src="https://img.shields.io/badge/Instagram%20Graph%20API-17253F?style=flat-square&logo=instagram&logoColor=5EEAD4" alt="Instagram Graph API"></td>
  </tr>
  <tr>
    <td width="130"><code>data/</code><br><b>데이터</b></td>
    <td><img src="https://img.shields.io/badge/SQL%20(SQLD)-17253F?style=flat-square" alt="SQL (SQLD)"> <img src="https://img.shields.io/badge/Tableau-17253F?style=flat-square" alt="Tableau"> <img src="https://img.shields.io/badge/Streamlit-17253F?style=flat-square&logo=streamlit&logoColor=5EEAD4" alt="Streamlit"></td>
  </tr>
  <tr>
    <td width="130"><code>collab/</code><br><b>협업</b></td>
    <td><img src="https://img.shields.io/badge/Slack-17253F?style=flat-square" alt="Slack"> <img src="https://img.shields.io/badge/Notion-17253F?style=flat-square&logo=notion&logoColor=5EEAD4" alt="Notion"></td>
  </tr>
</table>

<br>

## <code>~/contact</code> 연락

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

<p align="center"><sub><code>$ exit 0</code> &nbsp;— thanks for reading</sub></p>
