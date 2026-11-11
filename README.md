<p align="center">
  <img src="assets/banner.png" alt="문세진 · AX · AI Automation · Agent Operations" width="100%">
</p>

<p align="center">
  <a href="#프로젝트"><b>프로젝트</b></a> &nbsp;·&nbsp;
  <a href="#경력"><b>경력</b></a> &nbsp;·&nbsp;
  <a href="#문제-해결-사례"><b>사례</b></a> &nbsp;·&nbsp;
  <a href="#기술"><b>기술</b></a> &nbsp;·&nbsp;
  <a href="#연락"><b>연락</b></a>
</p>

<p align="center">
  상명대학교 소프트웨어학과 졸업(2025.08) &nbsp;|&nbsp; 신입 AX(AI 전환·자동화) 직무 지원 중 &nbsp;|&nbsp; Seoul
</p>

<p align="center">
  <img src="assets/stats.png" alt="에이전트 5개, 운영 규칙 30개, 자동 시험 40개, 건당 3분, 90분에서 2분" width="100%">
</p>

<br>

## 프로젝트

### 청년모아모아 &nbsp;<sub>웹 + 중계 API + 앱인토스 미니앱 + 운영 콘솔 · 2026.09 ~ 현재</sub>

청년 정책이 흩어져 있고 신청 기한이 짧아 놓치기 쉽다는 문제에서 시작했습니다. 온통청년 오픈API를 가공하는 중계 API와 앱인토스 미니앱을 배포했고, 출시 후 이용자가 일 1~2명으로 줄어 유입이 병목이라 판단해 **인스타그램 카드뉴스·릴스 운영을 에이전트 파이프라인으로 자동화**했습니다.

<p align="center">
  <img src="assets/pipeline.png" alt="수집, 제작, 게이트, 게시, 측정, 제안, 승인으로 이어지는 운영 파이프라인" width="100%">
</p>

<table>
  <tr>
    <td width="130"><b>구조</b></td>
    <td>수집 → 제작 → 게시 → 측정 → 개선 루프를 <b>에이전트 5개와 결정적 스크립트</b>로 분리했습니다. 모델이 필요한 작업(기획·카피)은 로컬 예약 작업, 게시·지표 수집은 GitHub Actions에서 실행합니다.</td>
  </tr>
  <tr>
    <td><b>검증</b></td>
    <td>규칙 30개를 ID로 일원화하고, 하네스(harness)가 제작 산출물·게시 직전 상태·에이전트 프롬프트 변질을 점검합니다. <b>pytest 40개</b>를 GitHub Actions에서 자동 실행하며, 이 시험이 하네스의 실제 버그를 찾아냈습니다.</td>
  </tr>
  <tr>
    <td><b>가드레일</b></td>
    <td>표본 5건 미만이면 결론을 내지 않는 "판단 보류" 규칙, 게시 직전 점검 게이트, 사후 보류, 중복 게시 방지를 구현했습니다.</td>
  </tr>
  <tr>
    <td><b>운영 콘솔</b></td>
    <td>Next.js(Vercel)로 게시 대기함·제안 승인·보류를 처리합니다. 배포판은 관리자 로그인 후에만 운영 기능이 열립니다.</td>
  </tr>
  <tr>
    <td><b>역할</b></td>
    <td>구현은 Claude Code로 수행했고, 기획·검수 기준·안전장치·운영은 직접 담당했습니다.</td>
  </tr>
  <tr>
    <td><b>한계</b></td>
    <td>성장 수치(팔로워 등)는 아직 성과로 말하지 않습니다. 이 프로젝트의 결과물은 측정 가능한 운영 루프와 소표본 오판 방지 장치입니다.</td>
  </tr>
</table>

<p>
  <a href="https://tossminiapp.com/s/FI8TEU6k"><img src="https://img.shields.io/badge/앱인토스_미니앱-0064FF?style=for-the-badge&logoColor=white" alt="앱인토스 미니앱"></a>
  <a href="https://www.instagram.com/youth.collect/"><img src="https://img.shields.io/badge/@youth.collect-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="인스타그램 youth.collect"></a>
  <a href="https://youthcollect-ops.vercel.app"><img src="https://img.shields.io/badge/운영_콘솔-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="운영 콘솔"></a>
</p>

<sub>운영 코드는 토큰 등 비밀을 다루므로 비공개 저장소에서 관리합니다. 운영 콘솔의 공개 화면은 읽기 전용입니다.</sub>

<br>

## 경력

### 페이타랩(패스오더) &nbsp;<sub>2026.01 ~ 2026.03</sub>

<table>
  <tr>
    <td width="130"><b>문제 발견·자동화</b></td>
    <td>점주 정보 수정 요청이 여러 팀을 거쳐 오래 걸리는 문제를 발견하고, 접수 → 알림 → 처리 → 완료 안내를 자동화했습니다. 일 10건 내외를 담당자 직접 처리 없이 <b>건당 평균 약 3분</b>에 처리했습니다.<br><sub>반응형 접수 웹 · Google Sheets · Apps Script · 슬랙 알림 · Playwright</sub></td>
  </tr>
  <tr>
    <td><b>예외 처리</b></td>
    <td>자동화 중 발생한 팝업 예외 오류를 과거 시도 기록에서 유형별로 찾아 규칙화해 해결했습니다.</td>
  </tr>
  <tr>
    <td><b>리포트·추천</b></td>
    <td>점주별 성과 리포트 UI를 개발하고, Claude와 가중치 기반 프로모션 추천 규칙을 설계했으며, 열람·신청 추적과 슬랙 알림을 구축한 뒤 인수인계했습니다.</td>
  </tr>
</table>

<br>

## 문제 해결 사례

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <h3>90분 → 2분</h3>
      <b>국립중앙청소년수련원 업무 자동화</b><br><br>
      <sub>담당자 인터뷰로 규칙을 정리하고, 반대 의견은 최소 버전 시연으로 설득했습니다. 보안 제약은 USB 실행형으로 해결했습니다.</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <h3>매출 +27% · 회원 +21%</h3>
      <b>소도몰 매장 운영 재설계</b><br><br>
      <sub>"왜 안 들어오고 왜 망설일까"로 문제를 다시 정의하고, 바꾸고 바로 측정했습니다.</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <h3>71팀 중 결선</h3>
      <b>LH 지식산업센터 공실률 저감 제안</b><br><br>
      <sub>낯선 도메인에서 비교 기준부터 설계하고 QGIS로 시각화했습니다.</sub>
    </td>
  </tr>
</table>

<br>

## 기술

<table>
  <tr>
    <td width="130"><b>AI · 자동화</b></td>
    <td><code>Claude Code</code> <code>MCP</code> <code>Playwright</code> <code>Google Apps Script</code> <code>GitHub Actions</code></td>
  </tr>
  <tr>
    <td><b>개발</b></td>
    <td><code>Python</code> <code>Next.js</code> <code>React</code> <code>Vercel</code> <code>pytest</code></td>
  </tr>
  <tr>
    <td><b>데이터</b></td>
    <td><code>SQL</code> <code>Instagram Graph API</code> <code>Tableau</code> <code>Streamlit</code></td>
  </tr>
  <tr>
    <td><b>협업</b></td>
    <td><code>Slack</code> <code>Notion</code></td>
  </tr>
</table>

<details>
<summary><b>자격 · 교육</b></summary>
<br>

- 마케팅기획전문가 1급 (한국검정평가원, 2025.11)
- SQLD (K data, 2024.09)
- SK AI Dream Camp: 데이터 분석 및 ML 학습 (2025.05 ~ 2025.07)
- BDA(Big Data Analysis) 학회 10기: 지표설계 및 고객분석 (2025.03 ~ 2025.07)
- 2기 천안형 스타 디지털 인재육성 프로그램 (2024.04 ~ 2024.08)
- 네이버 부스트코스 Generative AI·Data Science (2024.07 ~ 2024.11)

</details>

<details>
<summary><b>학습 기록 저장소</b></summary>
<br>

[DataAnalysis](https://github.com/moonsejin315/DataAnalysis) · [Python](https://github.com/moonsejin315/Python) · [SQL](https://github.com/moonsejin315/SQL) · [Tableau](https://github.com/moonsejin315/Tableau) · [Indicator_Design_and_Customer_Analysis](https://github.com/moonsejin315/Indicator_Design_and_Customer_Analysis)

</details>

<br>

## 연락

<p>
  <a href="mailto:moonsejin315@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a>
  <a href="https://www.linkedin.com/in/%EC%84%B8%EC%A7%84-%EB%AC%B8-9b91832b3/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://public.tableau.com/app/profile/sejin.moon/vizzes"><img src="https://img.shields.io/badge/Tableau_Public-006F8E?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau Public"></a>
  <a href="https://moonsejin315.tistory.com/"><img src="https://img.shields.io/badge/Blog-FF5A4A?style=for-the-badge&logo=tistory&logoColor=white" alt="Blog"></a>
</p>
