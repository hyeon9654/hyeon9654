# 박현민

**백엔드 개발 · Java / Spring Boot**

입출금·이체 API와 방문요양 후기 관리 기능을 만들었습니다. 개인 프로젝트로는 노래를 연습하면서 내 음정을 확인할 수 있는 **VocalScore**를 개발하고 있습니다.

## 기술 스택

| 분야 | 사용 기술 |
| :--- | :--- |
| **백엔드** | <img src="https://skillicons.dev/icons?i=java,spring,nodejs,express&amp;theme=dark" height="34" alt="" /><br />Java · Spring Boot · JPA · JDBC · Node.js · Express · REST API · JWT |
| **데이터** | <img src="https://skillicons.dev/icons?i=postgres,mysql,supabase&amp;theme=dark" height="34" alt="" /><br />PostgreSQL · MySQL · Supabase · SQL |
| **웹** | <img src="https://skillicons.dev/icons?i=ts,react,js,html,css&amp;theme=dark" height="34" alt="" /><br />TypeScript · React · JavaScript · HTML/CSS · Web Audio API · IndexedDB |
| **인프라·협업·테스트** | <img src="https://skillicons.dev/icons?i=aws,git,github,postman&amp;theme=dark" height="34" alt="" /><br />AWS VPC · Git · GitHub · Postman · JUnit |
| **AI 연동** | Gemini API 연동 · 응답 검증 및 결과 저장 |

## 프로젝트

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/hyeon9654/regular-project-2">Fink!</a></h3>
<p><sub>팀 프로젝트 · 은행 업무 시스템</sub></p>
<a href="https://github.com/hyeon9654/regular-project-2"><img src="./fink-dashboard.png" width="390" alt="Fink! 직원 업무 대시보드. 처리할 사건과 업무 상태가 표시됩니다." /></a>
<br /><sub>직원 웹 · 예시 데이터</sub>
<p>서버1의 거래 요청 API와 서버2의 원장 API를 담당했습니다. 같은 요청번호로 거래가 다시 들어왔을 때 원장에 확정된 결과부터 조회하도록 구현했고, AWS VPC 구성에도 참여했습니다.</p>
<p><code>Java</code> <code>Spring Boot</code> <code>PostgreSQL</code> <code>AWS</code></p>
<p><a href="https://github.com/hyeon9654/regular-project-2#-아키텍처">아키텍처</a> · <a href="https://github.com/hyeon9654/regular-project-2">저장소</a></p>
</td>
<td width="50%" valign="top">
<h3>VocalScore</h3>
<p><sub>개인 프로젝트 · 보컬 연습 웹 앱</sub></p>
<img src="./vocalscore-home.png" width="390" alt="VocalScore 홈. 노래 연습과 음역 측정 메뉴, 음정 그래프 예시가 보입니다." />
<br /><sub>홈 화면 · 음정 그래프는 기능 예시</sub>
<p>마이크로 들어온 음정을 피아노 롤에 표시합니다. 내 음역을 측정하고 기준음을 따라 연습한 뒤, 저장한 기록에서 음정 흐름을 다시 볼 수 있습니다.</p>
<p><code>React</code> <code>TypeScript</code> <code>Web Audio API</code> <code>IndexedDB</code></p>
<p><a href="./vocalscore-piano-roll.webp">피아노 롤 화면</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/limjunhee/oncare_backend">ONCARE SCHEDULE</a></h3>
<p><sub>팀 프로젝트 · 방문요양 일정과 후기 관리</sub></p>
<a href="https://github.com/limjunhee/oncare_backend"><img src="./oncare-sentiment-summary.png" width="390" alt="ONCARE SCHEDULE 후기 감정 분류 통계 화면" /></a>
<br /><sub>관리자 후기 분석 통계</sub>
<p>방문 후기 관리 API와 Gemini 연동을 맡았습니다. 후기 본문의 해시와 감정 분류 값을 확인해 기존 분석을 재사용하고, 본문이 바뀐 후기는 다시 분석하도록 구현했습니다.</p>
<p><code>Java</code> <code>Spring Boot</code> <code>MySQL</code> <code>Gemini API</code></p>
<p><a href="https://github.com/limjunhee/oncare_backend/blob/main/src/main/java/oncare_backend/service/ReviewSentimentService.java">후기 감정 분석 코드</a> · <a href="https://github.com/limjunhee/oncare_backend">저장소</a></p>
</td>
<td width="50%" valign="top">
<h3>AI Study Indexer</h3>
<p><sub>팀 졸업작품 · 학습 자료 요약과 퀴즈</sub></p>
<img src="./study-indexer.png" width="390" alt="AI Study Indexer 자료 분석 화면. 첨부 자료와 생성된 요약 결과가 보입니다." />
<br /><sub>첨부 자료와 요약 결과 조회</sub>
<p>팀장과 백엔드 개발을 맡았습니다. 회원가입·로그인, 사용자·과목 관리 API와 JWT 인증을 구현하고, AI 퀴즈 생성 요청부터 학습 결과 저장까지 연결했습니다.</p>
<p><code>TypeScript</code> <code>Express</code> <code>PostgreSQL</code> <code>JWT</code></p>
</td>
</tr>
</table>

## 그 밖의 프로젝트와 학습 기록

- [무인 장비 대여 시스템](https://github.com/hyeon9654/miniproject2) · Java와 JDBC로 고장·파손 신고를 저장하는 기능을 구현했습니다.
- [Java·JDBC](https://github.com/hyeon9654/2026_BACKEND) · [Spring Boot](https://github.com/hyeon9654/springweb) · [Python](https://github.com/hyeon9654/python) · [JavaScript·프론트엔드](https://github.com/hyeon9654/2026_FRONTEND)
