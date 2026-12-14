# 박현민 · 백엔드 개발자

Java와 Spring Boot로 입출금·이체 API와 방문요양 후기 관리 기능을 만들었습니다. 개인 프로젝트로는 노래 연습 중 내 음정을 화면에서 확인할 수 있는 VocalScore를 개발하고 있습니다.

## 프로젝트

### Fink! | 은행 업무 시스템

`Java` · `Spring Boot` · `PostgreSQL` · `AWS`

은행 업무를 구현하는 팀 프로젝트에서 입금·출금·내부 이체 API를 맡았습니다. 원장에 거래가 반영된 뒤 응답이 끊기면, 같은 요청번호로 다시 들어온 거래는 원장의 확정 결과부터 조회하도록 구현했습니다. 서비스 서버와 원장 서버를 분리하는 AWS 네트워크 구성에도 참여했습니다.

[저장소](https://github.com/hyeon9654/regular-project-2)

### ONCARE SCHEDULE | 방문요양 일정·후기 관리

`Java` · `Spring Boot` · `MySQL` · `Gemini API`

방문 후기 관리 API와 Gemini 감정 분석 연동을 맡았습니다. 후기 본문이 그대로이고 저장된 감정 분류가 유효하면 이전 분석 결과를 사용합니다. 본문을 수정하면 다시 분석하고, 결과와 본문의 해시를 함께 저장합니다.

[저장소](https://github.com/limjunhee/oncare_backend) · [후기 감정 분석 코드](https://github.com/limjunhee/oncare_backend/blob/main/src/main/java/oncare_backend/service/ReviewSentimentService.java)

### VocalScore | 보컬 연습 웹 앱

`React` · `TypeScript` · `Web Audio API` · `IndexedDB`

마이크로 입력한 음정을 피아노 롤에 실시간으로 표시합니다. 음역을 측정하고 기준음을 따라 연습할 수 있으며, 저장한 연습 기록에서 음정 변화를 다시 볼 수 있습니다.

<img src="./vocalscore-piano-roll.webp" alt="VocalScore 연습 화면. 피아노 롤에 기준음 막대와 현재 위치가 표시되어 있습니다." width="760" />

### AI Study Indexer | 학습 자료 기반 AI 학습 서비스

`TypeScript` · `Node.js` · `Express` · `PostgreSQL` · `JWT`

졸업작품에서 팀장과 백엔드 개발을 맡았습니다. 회원가입·로그인, 사용자·과목 관리 API를 구현했고, AI 퀴즈 생성 요청부터 학습 결과 저장까지 연결했습니다.

## 학습 기록

[Java·JDBC](https://github.com/hyeon9654/2026_BACKEND) · [Spring Boot](https://github.com/hyeon9654/springweb) · [Python](https://github.com/hyeon9654/python)
