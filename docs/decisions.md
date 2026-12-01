# PMS 설계 결정

## 2026-12-02 초기 프로젝트 구성

| 결정 | 이유 |
| --- | --- |
| 하나의 저장소에 `backend/`, `frontend/`, `docs/`를 둔다. | 애플리케이션별로 실행하고 빌드하면서 관련 요구사항과 설계 이력을 함께 관리할 수 있다. |
| 백엔드는 Java 21, Spring Boot, Spring Web과 Maven Wrapper로 시작한다. | Java LTS 버전으로 HTTP API 개발 환경을 구성하고, Maven Wrapper로 개발 환경마다 같은 Maven 버전을 사용한다. |
| 프런트엔드는 React, TypeScript, Vite와 npm을 사용한다. | TypeScript로 입력값과 응답의 타입을 표현하고, Vite로 개발 서버와 프로덕션 빌드를 실행할 수 있다. npm 잠금 파일로 의존성 버전을 기록한다. |
| 초기 구성은 두 프로젝트의 기본 템플릿과 실행 안내까지로 한다. | 프로젝트 관리 기능의 업무 규칙과 인수 기준을 먼저 합의한 뒤 DB와 인증을 설계할 수 있다. |
