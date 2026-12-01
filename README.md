# PMS

프로젝트 관리 시스템(Project Management System)입니다.

| 경로 | 내용 |
| --- | --- |
| [backend](backend/) | Spring Boot, Java 21, Maven Wrapper |
| [frontend](frontend/) | React, TypeScript, Vite |
| [docs/requirements.md](docs/requirements.md) | 사용자 시나리오, 업무 규칙, 예외, 인수 기준 |
| [docs/decisions.md](docs/decisions.md) | 주요 설계 결정과 선택 이유 |

## 로컬 실행

JDK 21과 Node.js 24(npm 포함)가 필요합니다. Windows PowerShell에서 `java -version`, `node --version`, `npm.cmd --version`으로 확인하세요. `JAVA_HOME`은 JDK 21 설치 경로를 가리켜야 합니다.

저장소 루트에서 각 명령을 별도 터미널로 실행합니다.

### 백엔드

```powershell
Set-Location backend
.\mvnw.cmd spring-boot:run
```

기본 주소는 `http://localhost:8080`입니다. 실행 로그의 `Started PmsApplication`으로 시작 여부를 확인합니다.

### 프런트엔드

```powershell
Set-Location frontend
npm.cmd ci
npm.cmd run dev
```

기본 주소는 `http://localhost:5173`입니다. 5173 포트가 사용 중이면 Vite가 출력하는 주소로 접속하세요.

## 테스트와 빌드

백엔드 디렉터리에서 `.\mvnw.cmd test`를 실행합니다. 프런트엔드 디렉터리에서는 의존성을 설치한 뒤 `npm.cmd run lint`와 `npm.cmd run build`를 실행합니다.
