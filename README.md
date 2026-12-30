# debullMonkey

**Full-stack Developer · AI Agents & Business Intelligence**

사람이 질문하면 데이터를 찾고, SQL을 실행하고, 결과를 차트로 보여 주는 BI 제품을 만듭니다.  
요즘 가장 많이 고민하는 질문은 **“에이전트가 끝냈다는 일을 어떻게 확인할까?”** 입니다.

[기술 블로그](https://eiiyy12.tistory.com/) · [대표 프로젝트](https://github.com/debullMonkey/screen-agent) · [에이전트 실험 기록](https://eiiyy12.tistory.com/219)

## 일할 때 중요하게 보는 것

| 주제 | 설계할 때 던지는 질문 |
| :--- | :--- |
| 자연어 데이터 분석 | 테이블을 조인한 뒤에도 매출 합계가 맞을까? 집계 단위와 테이블 관계를 먼저 확인합니다. |
| 에이전트 검증 | 모델이 성공을 선언했을 때 실제 화면도 바뀌었을까? 작업별로 완료 조건을 정하고 결과를 검사합니다. |
| 제품 운영 | 모델이나 DB를 바꿔도 같은 질문에 올바르게 답할까? 반복되는 오류를 회귀 테스트에 추가합니다. |

## [screen-agent](https://github.com/debullMonkey/screen-agent)

웹 화면을 읽고 클릭과 입력을 수행하는 개인 프로젝트입니다. 장바구니에 상품을 담아 달라는 요청을 예로 들면, 에이전트는 화면에서 상품과 옵션을 찾고 선택한 뒤 장바구니 상태를 확인합니다. 결제 단계에서는 사용자에게 제어권을 넘깁니다.

`Python` · `Playwright` · `MCP` · `FastAPI`

[설계와 실행 방법](https://github.com/debullMonkey/screen-agent#readme) · [평가 방법과 한계](https://github.com/debullMonkey/screen-agent/blob/main/docs/STATUS.md)

## 기술 노트

- [도구 호출은 파싱됐는데, 인자까지 맞았을까?](https://eiiyy12.tistory.com/219) — Gemma 4 26B의 호출 정확도와 응답 속도 실측
- [웹 에이전트의 거짓 완료를 막는 설계](https://eiiyy12.tistory.com/220) — 실제 화면의 상태로 성공 여부를 판단하는 방법
- [429 오류가 났을 때 다시 시도할지 결정하는 기준](https://eiiyy12.tistory.com/223) — 호출 한도와 에이전트 루프 제어
- [AI 에이전트는 누구의 권한으로 데이터를 볼까?](https://eiiyy12.tistory.com/224) — 사용자 권한과 데이터 접근 범위

## 주로 쓰는 도구

| 영역 | 기술 |
| :--- | :--- |
| AI 서비스 | Python, FastAPI, LangGraph, LangChain, MCP |
| 웹 애플리케이션 | Java, Spring Boot, MyBatis, React, Redux Toolkit, ECharts |
| 데이터 | SQL, PostgreSQL, Oracle, MariaDB, DB2, SQL Server, Tibero, Hive |
