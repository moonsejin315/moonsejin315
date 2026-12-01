<div align="center">

<p>
<a href="https://moonsejin-resume.vercel.app"><picture><source media="(max-width: 600px)" srcset="assets/hero-mobile.svg"><img src="assets/hero.svg" alt="문세진 MOON SEJIN. 신입 · AX / AI 자동화. AI 에이전트에게 목표와 완료 조건을 맡기고, 결과를 검증해 서비스로 배포·운영합니다." width="100%"></picture></a>
</p>

<p>
<a href="https://moonsejin-resume.vercel.app"><img src="https://img.shields.io/badge/.%2Fresume%20----open-17253F?style=for-the-badge&logo=vercel&logoColor=5EEAD4" alt="./resume --open"></a>
<a href="mailto:moonsejin315@gmail.com"><img src="https://img.shields.io/badge/.%2Fmail%20----send-17253F?style=for-the-badge&logo=gmail&logoColor=5EEAD4" alt="./mail --send"></a>
<a href="https://moonsejin315.tistory.com/"><img src="https://img.shields.io/badge/tail%20--f%20blog-17253F?style=for-the-badge&logo=tistory&logoColor=5EEAD4" alt="tail -f blog"></a>
</p>

<p>
  <a href="#user-content-projects-대표-프로젝트"><code>~/projects</code></a> &nbsp;
  <a href="#user-content-cases-문제-해결-사례"><code>~/cases</code></a> &nbsp;
  <a href="#user-content-stack-보유-기술"><code>~/stack</code></a> &nbsp;
  <a href="#user-content-log-학력--자격--활동"><code>~/log</code></a> &nbsp;
  <a href="#user-content-contact-연락"><code>~/contact</code></a>
</p>

</div>

```ts
// 수동으로 하던 운영 업무를
// 에이전트 파이프라인으로 옮기고,
// 규칙이 지켜졌는지 코드로
// 검증하는 구조를 만듭니다.
// 실제 계정과 데이터로 운영합니다.
const moonSejin = {
  role: '신입 · AX / AI 자동화',
  education:
    '상명대 소프트웨어학과 (2025.08)',
  location: 'Seoul',
  workflow: [
    '목표·완료 조건',
    '에이전트 위임',
    '결과 검증',
    '배포·운영',
  ],
};
```

<p>
<a href="https://moonsejin-resume.vercel.app"><picture><source media="(max-width: 600px)" srcset="assets/stats-mobile.svg"><img src="assets/stats.svg" alt="에이전트 5개 (청년모아모아 운영 파이프라인), 일 자동 처리 10건 (페이타랩 · 점주 정보 수정), 하루 확인 시간 60분→3분 (수정된 부분만 확인), 업무 시간 90분→2분 (수련원 반복 업무 자동화)" width="100%"></picture></a>
</p>

<br>

## <code>~/projects</code> 대표 프로젝트

### <code>01</code> 청년모아모아

<sub><b>stack</b> 웹 + 중계 API + 앱인토스 미니앱 + 운영 콘솔<br><b>period</b> 2026.09 ~ 현재 &nbsp;·&nbsp; <b>status</b> 🟢 월·수·금 자동 게시 중</sub>

<p>
<a href="https://www.instagram.com/youth.collect/"><picture><source media="(max-width: 600px)" srcset="assets/pipeline-mobile.svg"><img src="assets/pipeline.svg" alt="청년모아모아 운영 루프: 수집, 제작, 게시, 측정, 개선 후 반복. 게시와 개선 단계에 검증과 사람의 판단이 들어갑니다." width="100%"></picture></a>
</p>

<table>
  <tr>
    <td width="100"><code>problem</code><br><b>문제</b></td>
    <td>청년 정책이 흩어져 있고 신청 기한이 짧아 놓치기 쉽습니다. 온통청년 오픈API를 가공하는 중계 API와 미니앱을 배포했지만, 출시 직후 이용자가 일 1~2명으로 줄어 유입이 병목이라고 판단했습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>action</code><br><b>행동</b></td>
    <td>콘텐츠의 수집 → 제작 → 게시 → 측정 → 개선 루프를 에이전트 5개와 결정적 스크립트로 분리했습니다. 기획·카피는 로컬 예약 작업의 AI가, 게시·지표 수집은 GitHub Actions의 스크립트가 맡아 추가 API 결제 없이 컴퓨터가 꺼져 있어도 동작하도록 설계했습니다. 릴스는 AI가 장면을 구성하면 코드가 숫자를 원문과 대조하고 영상·배경음악·썸네일을 만듭니다.</td>
  </tr>
  <tr>
    <td width="100"><code>test</code><br><b>검증</b></td>
    <td>규칙 32개를 ID로 일원화(AGENTS.md)하고, 하네스(harness.py)가 제작 산출물·게시 직전 상태·에이전트 프롬프트 변질을 점검합니다. pytest 160여 개를 GitHub Actions에서 자동 실행합니다. 첫 40개를 작성하며 하네스의 실제 버그(비밀 패턴 발견 시 예외로 중단)를 찾아 수정했습니다. 표본 5건 미만이면 결론을 내지 않는 "판단 보류" 장치를 두었습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>ops</code><br><b>운영</b></td>
    <td>Next.js 운영 콘솔(Vercel)에서 게시 대기함·제안 승인·게시 보류를 처리하고 방문·유입 지표를 확인합니다. 배포판은 관리자 로그인 후에만 운영 기능이 열립니다. 제작 결과는 카카오톡 요약으로 받고, 게시 전에 콘솔에서 미리 보고 보류할 수 있습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>result</code><br><b>결과</b></td>
    <td>전환 전 게시물 도달 중앙값이 카드뉴스 9(21건), 릴스 109(5건)인 것을 확인해 릴스 중심으로 전환했습니다. 표본이 작아 우열은 확정하지 않았고, 앱 유입 증가는 아직 확인하지 못했습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>role</code><br><b>역할</b></td>
    <td>구현은 Claude Code로 수행했고, 기획·검수 기준·안전장치·운영은 직접 담당했습니다.</td>
  </tr>
</table>

<p><code>Next.js</code> <code>Vercel</code> <code>GitHub Actions</code> <code>pytest</code> <code>Instagram Graph API</code> <code>OpenAPI</code></p>

<p>
<a href="https://tossminiapp.com/s/FI8TEU6k"><img src="https://img.shields.io/badge/%EC%95%B1%EC%9D%B8%ED%86%A0%EC%8A%A4%20%EB%AF%B8%EB%8B%88%EC%95%B1-0064FF?style=for-the-badge" alt="앱인토스 미니앱"></a>
<a href="https://www.instagram.com/youth.collect/"><img src="https://img.shields.io/badge/%40youth.collect-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="@youth.collect"></a>
<a href="https://youthcollect-ops.vercel.app"><img src="https://img.shields.io/badge/%EC%9A%B4%EC%98%81%20%EC%BD%98%EC%86%94-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="운영 콘솔"></a>
</p>

<sub>🔒 운영 코드는 토큰 등 비밀을 다루므로 비공개 저장소에서 관리합니다. 운영 콘솔의 공개 화면은 읽기 전용입니다.</sub>

<br><br>

### <code>02</code> 페이타랩(패스오더) 점주 정보 수정 자동화

<sub><b>stack</b> 반응형 접수 웹 · Google Sheets · Apps Script · Slack · Playwright<br><b>period</b> 2026.01 ~ 2026.03 &nbsp;·&nbsp; <b>status</b> 경력</sub>

```diff
@@ 점주 정보 수정 · 일 10건 내외 @@
- 기존 처리 시간     60분
+ 하루 확인 시간      3분   # 수정된 부분만 확인
```

<p align="center"><code>접수</code> → <code>알림</code> → <code>처리</code> → <code>완료 안내</code> &nbsp;<b>↻ loop</b></p>

<table>
  <tr>
    <td width="100"><code>problem</code><br><b>문제</b></td>
    <td>점주 정보 수정 요청이 여러 팀을 거쳐 처리되어, 기존에는 처리에 60분이 걸렸습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>action</code><br><b>행동</b></td>
    <td>접수 → 알림 → 처리 → 완료 안내 전 과정을 자동화했습니다. 반응형 접수 웹, Google Sheets·Apps Script, 슬랙 알림, Playwright를 사용했습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>fix</code><br><b>해결</b></td>
    <td>자동화 중 발생한 팝업 예외 오류를 과거 시도 기록에서 유형별로 찾아 규칙화해 해결했습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>result</code><br><b>결과</b></td>
    <td>일 10건 내외를 담당자가 직접 처리하지 않고 자동으로 처리했고, 담당자는 수정된 부분만 확인하면 돼서 하루 약 3분이면 충분했습니다. (기존 60분 → 하루 약 3분)</td>
  </tr>
  <tr>
    <td width="100"><code>extend</code><br><b>확장</b></td>
    <td>점주별 성과 리포트 UI를 개발하고, Claude와 가중치 기반 프로모션 추천 규칙을 설계했습니다. 열람·신청 추적과 슬랙 알림을 구축한 뒤 인수인계했습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>role</code><br><b>역할</b></td>
    <td>문제 발견부터 자동화 구축, 예외 규칙화, 인수인계까지 담당했습니다.</td>
  </tr>
</table>

<p><code>Google Apps Script</code> <code>Playwright</code> <code>Slack API</code> <code>Claude</code></p>

<br>

### <code>03</code> 국립중앙청소년수련원 업무 자동화

<sub><b>stack</b> 학생 분반 배치 · 역량 평가 자동화 프로그램 (USB 실행형)<br><b>period</b> 2024.04 ~ 2024.08 &nbsp;·&nbsp; <b>status</b> 천안형 스타 디지털 인재육성 프로그램 2기</sub>

```diff
@@ 수련원 반복 업무 · 학생 분반 배치 / 역량 평가 @@
- 자동화 전     90분
+ 자동화 후      2분
```

<table>
  <tr>
    <td width="100"><code>problem</code><br><b>문제</b></td>
    <td>학생 분반 배치와 역량 평가라는 수련원의 반복 업무에 90분이 걸리고 있었습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>action</code><br><b>행동</b></td>
    <td>담당자 인터뷰로 규칙을 먼저 정리한 뒤 자동화 프로그램을 만들었습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>buy-in</code><br><b>설득</b></td>
    <td>도입에 반대하는 의견은 말이 아니라 최소 기능 버전을 직접 시연해 설득했습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>fix</code><br><b>해결</b></td>
    <td>보안 제약은 USB 실행형으로 만들어 해결했습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>result</code><br><b>결과</b></td>
    <td>반복 업무 시간을 90분에서 2분으로 줄였습니다.</td>
  </tr>
  <tr>
    <td width="100"><code>role</code><br><b>역할</b></td>
    <td>인터뷰, 규칙 정리, 시연, 제작까지 직접 수행한 프로젝트입니다.</td>
  </tr>
</table>

<p><code>업무 자동화</code> <code>요구사항 인터뷰</code> <code>최소 기능 시연</code> <code>보안 제약 대응</code></p>

<br>

## <code>~/cases</code> 문제 해결 사례

### <code>71팀 중 결선</code> LH 지식산업센터 공실률 저감 제안

<sub>공모전</sub>

낯선 도메인에서 비교 기준부터 설계하고 QGIS로 시각화했습니다.

<br>

## <code>~/stack</code> 보유 기술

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

## <code>~/log</code> 학력 · 자격 · 활동

```text
$ git log --graph
* 2025.11.25  (cert)
|   마케팅기획전문가 1급
|   └─ 한국검정평가원
|
* 2020.03 ~ 2025.08  (edu)
|   상명대학교 소프트웨어학과 졸업
|
* 2025.05 ~ 2025.07  (act)
|   SK AI Dream Camp
|   └─ 데이터 분석 및 ML 학습
|
* 2025.03 ~ 2025.07  (act)
|   BDA (Big Data Analysis)
|   └─ 지표 설계 및 고객 분석
|
* 2024.10 ~ 2024.11  (act)
|   네이버 부스트코스 〈Generative AI〉
|   └─ 생성형 AI 활용 프롬프트 학습 및 창작
|
* 2024.09.28  (cert)
|   SQLD
|   └─ 한국데이터산업진흥원
|
* 2024.04 ~ 2024.08  (act)
|   천안형 스타 디지털 인재육성 프로그램 2기
|   └─ 국립중앙청소년수련원 학생 분반 배치 및 역량 평가 업무 자동화 프로그램 제작
|
* 2024.07 ~ 2024.08  (act)
|   네이버 부스트코스 〈Data Science〉
|   └─ 데이터 분석 라이브러리, 파이썬, 머신러닝 학습
```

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

## <code>~/contact</code> 연락

<p>
<a href="mailto:moonsejin315@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a>
<a href="https://www.linkedin.com/in/%EC%84%B8%EC%A7%84-%EB%AC%B8-9b91832b3/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
<a href="https://public.tableau.com/app/profile/sejin.moon/vizzes"><img src="https://img.shields.io/badge/Tableau%20Public-006F8E?style=for-the-badge" alt="Tableau Public"></a>
<a href="https://moonsejin315.tistory.com/"><img src="https://img.shields.io/badge/Blog-FF5A4A?style=for-the-badge&logo=tistory&logoColor=white" alt="Blog"></a>
</p>

<br>

<p align="center"><sub><code>$ exit 0</code> &nbsp;— thanks for reading</sub></p>
