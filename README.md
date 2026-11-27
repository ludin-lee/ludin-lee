<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=260&color=0:0d1117,50:1f6feb,100:58a6ff&text=Ludin%20World&fontColor=ffffff&fontSize=78&fontAlignY=38&desc=코딩을%20사랑하고%20사랑을%20코딩하는%20개발자&descAlignY=60&descSize=20&animation=fadeIn" width="100%"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1200&color=58A6FF&center=true&vCenter=true&width=640&lines=Backend+Engineer+%C2%B7+5y+3m;Network+Engineer+%E2%86%92+Backend+Engineer;AI%EC%97%90+%EC%8B%A4%ED%96%89%EC%9D%84%2C+%EA%B2%BD%EA%B3%84%EB%8A%94+%EB%82%B4%EA%B0%80+%EC%84%A4%EA%B3%84%ED%95%9C%EB%8B%A4;Go+%C2%B7+NestJS+%C2%B7+Spring+Boot+%C2%B7+AWS" alt="Typing SVG"/></a>

<br/>

<a href="https://ludin-rich.tistory.com/"><img src="https://img.shields.io/badge/Blog-000000?style=for-the-badge&logo=tistory&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/%EB%AF%BC%EC%9A%A9-%EC%9D%B4-6037b8244/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://www.instagram.com/ludin_lee/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white"/></a>
<a href="https://www.npmjs.com/org/ludin-docs"><img src="https://img.shields.io/badge/@ludin--docs-CB3837?style=for-the-badge&logo=npm&logoColor=white"/></a>
<img src="https://myhits.vercel.app/api/hit/https%3A%2F%2Fgithub.com%2Fludin-lee?color=blue&label=visitors&size=large" alt="visitors"/>

</div>

<br/>

## 👋 About

```ts
const ludin = {
  name: "이민용 (Lee Min-Yong)",
  role: "Backend Engineer",
  career: "5y 3m — Network 2y → Backend 3y 6m",
  stack: ["Go", "NestJS", "Spring Boot", "PostgreSQL", "DynamoDB", "AWS"],
  superpower: "네트워크 장비부터 AWS VPC까지, 패킷이 지나가는 길을 다 안다",
  aiStyle: "실행은 Claude Code에, 경계·규칙·검증은 내가",
  extra: ["MENSA", "ENTP", "CCNP", "정보처리기사"],
};
```

> 카카오 알림톡·SMS 플랫폼의 **Go·NestJS 서버 2종을 Claude Code로 혼자 설계·구현해 6주 만에 운영 배포**했습니다.
> 서비스 경계·코드 규약·검증 절차를 규칙 파일로 고정하고, 권한 감사·스키마 검토·API 계약 대조를 별도 에이전트로 분리해
> 세션이 바뀌어도 AI가 같은 판단을 하게 만듭니다. **실행은 AI에 맡기되, 그 경계를 설계하는 것**이 제 강점입니다.

<br/>

## 📈 Numbers

<div align="center">

| ⚡ **6주** | 📨 **10만 건 · 500TPS** | 🚀 **3개월** | 👥 **200만 명** |
|:---:|:---:|:---:|:---:|
| 알림톡 플랫폼 서버 2종<br/>착수 → 운영 배포 | 운영 환경 예약 발송<br/>단일 잡 완주 | 구독형 멘토 플랫폼<br/>백엔드 단독 출시 | 병원비 환급 서비스<br/>유저 유입·서비스 안정화 |

</div>

<br/>

## 🛠 Projects

### 📨 대용량 알림톡 서비스 `2026.08 – 2026.11`
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white"/> <img src="https://img.shields.io/badge/Gin-008ECF?style=flat-square&logo=gin&logoColor=white"/> <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white"/> <img src="https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white"/> <img src="https://img.shields.io/badge/SQS-FF4F8B?style=flat-square&logo=amazonsqs&logoColor=white"/> <img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white"/>

- 발송 엔진(Go·DynamoDB)과 업무 API(NestJS·PostgreSQL)를 **SQS·HTTP로만 통신**하게 분리한 2-서버 아키텍처
- `job → batch → message` 3단 모델, S3 CSV 바이트 오프셋 배치 분할, 멱등키 중복 차단
- **10만 건 예약 발송 단일 잡 완주 (500TPS)** · DynamoDB 핫스팟을 클레임 샤드 해시 분산으로 해소
- 수신번호 AES-GCM 결정적 암호화 + HMAC 해시 인덱스, 방미통위 **전송자격인증 심사 기준** 대응 보안 구현

<details>
<summary>📊 커밋 1,000+ · PR 450+ · 코드 14만 라인 — 더 보기</summary>

- server·worker·poller 3개 바이너리, 배치 클레임·재시도·결과 마감 정책
- DynamoDB Streams → Firehose(Parquet) → S3 → Athena 발송 이력 아카이빙
- 월 1억 건 API 호출 로그를 PostgreSQL → Elasticsearch(ILM·S3 스냅샷)로 이전
- AWS WAF 관리형 규칙·SQLi 룰셋, 앱·WAF·VPC Flow·CloudTrail 로그 2년 보존
- 상위사 결과 조회 경합으로 생긴 **발송 결과 53건 유실**을 5구간 추적으로 원인 확정 → 재발 방지 가드 적용

</details>

### 🔁 쇼핑몰 재구매 자동화 SaaS `2026.10 – 진행중`
<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white"/> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/ECS-FF9900?style=flat-square&logo=amazonecs&logoColor=white"/> <img src="https://img.shields.io/badge/Toss_Payments-0064FF?style=flat-square&logo=toss&logoColor=white"/>

- 카페24·아임웹·식스샵 **3개 플랫폼 앱 연동** — 플랫폼 차이는 설치·수집·동기화 계층에만, 규칙·발송·분석은 공통 코드
- 브라우저 SDK + 웹훅 → SQS → 워커 행동 수집 파이프라인, `SKIP LOCKED` 기반 예약 발송 엔진
- 토스 빌링키 정기결제(선불 구독 + 후불 메시지 요금 합산 청구), 워커 cron 31개
- 착수 2개월, 서버+콘솔 웹 혼자 **약 520커밋 · PR 370+ · 6만 줄**

### 🎓 구독형 멘토 플랫폼 `2026.01 – 2026.08`
<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/> <img src="https://img.shields.io/badge/BullMQ-E34F26?style=flat-square&logo=bull&logoColor=white"/> <img src="https://img.shields.io/badge/Fargate-FF9900?style=flat-square&logo=awsfargate&logoColor=white"/> <img src="https://img.shields.io/badge/Kibana-005571?style=flat-square&logo=kibana&logoColor=white"/>

- 엔티티 67개 · REST API 360+, 백엔드 전 영역 단독 설계로 **3개월 만에 프로덕션 출시**
- Redis 분산 락으로 중복 결제 동시성 해결, 팝빌 세금계산서 역발행·원천징수 정산 자동화
- ECS Fargate 블루/그린 파이프라인 · ES+Kibana 로깅 스택 직접 구축 · AWS 월 $99 절감 + RDS Multi-AZ 전환

### 📚 [@ludin-docs](https://www.npmjs.com/org/ludin-docs) — 접근 통제형 OpenAPI 문서 미들웨어 `Side Project`
<img src="https://img.shields.io/npm/v/@ludin-docs/core?style=flat-square&logo=npm&color=CB3837"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white"/> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white"/>

- 로그인·역할별 문서 가시성·IP 화이트리스트·감사 로그가 붙은 Swagger 대체재, **6개 프레임워크 어댑터**
- `ludin lint`(문서 건강 점수) · `ludin diff`(breaking change 분류) · AI 에이전트용 **MCP 엔드포인트**
- UI 전체 단일 HTML gzip 36KB, 2주간 npm 9회 릴리스, 운영 중인 B2B API 문서에 실적용

<details>
<summary>🗂 이전 프로젝트 — 헬스케어 · 보험 · 메타버스 · 에듀테크</summary>

<br/>

| 프로젝트 | 스택 | 하이라이트 |
|---|---|---|
| **병원비 환급 서비스** | Kotlin · Spring Boot · jOOQ | 200만 유저 유입·일매출 1억 구간 안정화, 진료내역 20억 건 해시 파티셔닝 |
| **병원 서류 발급 앱** | Kotlin · Exposed · Kafka · Keycloak | MSA·Kafka 도입, 팀 Kafka 세미나 추진 |
| **보험 앱** | NestJS → Spring Boot | 멀티 PG(Toss·PortOne) 도입, 웹훅 결제 동시성 해결 |
| **보험 ERP · 백오피스** | NestJS · Spring Boot · Athena | Node → Kotlin v2 포팅, Athena 스냅샷 대시보드 |
| **메타버스 게임 채팅 서버** | Socket.io 4 · Redis Pub/Sub · pm2 | 클러스터 모드 도입, **반응속도 200%+ 개선** |
| **SaaS 코딩 교육 플랫폼** | Express · Alibaba Cloud · Agora | 백엔드 총괄, 서버·DB 아키텍처 설계 |

</details>

<br/>

## 🧭 Career

```
2026.01 ─ now   ● Backend Engineer   알림톡 발송 플랫폼 · 커머스 SaaS · 구독형 교육 플랫폼
2023.11 ─ 25.10 ● Backend Engineer   헬스케어 · 보험 플랫폼 (Kotlin v2 포팅, MSA)
2023.03 ─ 23.09 ● Backend Intern     메타버스 플랫폼 · 채팅 서버 · 코딩 교육 SaaS
2021.04 ─ 22.09 ● Network Engineer   공항 · 금융 · 방송 · IDC 사내망 구축/유지보수
2021.01 ─ 21.03 ● IT Ops Intern      Zabbix 모니터링 · 사내 인프라
```

<br/>

## 🧰 Tech Stack

<div align="center">

**Language**<br/>
<img src="https://skillicons.dev/icons?i=ts,js,go,kotlin,python" />

**Framework**<br/>
<img src="https://skillicons.dev/icons?i=nestjs,spring,nodejs,express,nextjs,flask" />

**Data & Messaging**<br/>
<img src="https://skillicons.dev/icons?i=postgres,mysql,dynamodb,mongodb,redis,elasticsearch,kafka" />

**Infra & DevOps**<br/>
<img src="https://skillicons.dev/icons?i=aws,docker,githubactions,linux,vercel,jest" />

**On-Premise**<br/>
<img src="assets/onprem.svg" alt="Cisco, Fortinet, Axgate" />

**AI**<br/>
<img src="assets/ai.svg" alt="Claude Code" />

</div>

<br/>

## 🎮 Mini Games

### 1. Packet Runner
<div align="center">
<img src="assets/packet-runner.svg" width="100%" alt="Packet Runner"/>
</div>

### 2. 새벽 3시 장애 대응 RPG

> 🚨 **[ALERT]** 새벽 3시. 알림톡 **발송 결과 53건**이 사라졌습니다. 당신의 선택은?

<details>
<summary>🅰 일단 서버를 재시작한다</summary>
<br/>

> 😇 재시작 완료. 평화가 찾아왔다…
> …다음 날 새벽 3시, 또 53건이 사라졌다.
>
> 💀 **GAME OVER** — 원인을 모르면 장애는 돌아온다.

</details>

<details>
<summary>🅱 Claude에게 "알아서 고쳐줘"라고 한다</summary>
<br/>

> 🤖 AI가 코드를 고치고 테스트를 전부 통과시켰다. 🎉
> 하지만 아무도 서버를 띄워 실측하지 않았다…
>
> 💀 **GAME OVER** — 테스트 통과는 완료 기준이 아니다. 검증은 사람의 몫.

</details>

<details>
<summary>🅲 발송 경로를 5구간으로 나눠 추적한다</summary>
<br/>

> 🔍 접수 → 배치 → 상위사 전송 → 결과 폴링 → 이력 반영…
> **원인 발견: 상위사 결과 조회 경합!** 이제 어떻게 할까?

<details>
<summary>&nbsp;&nbsp;&nbsp;🅲-1 핫픽스만 배포하고 잔다</summary>
<br/>

> 😴 이번 건은 막았다. 하지만 같은 실수를 다른 세션의 AI가 또 한다.
>
> 🟡 **NORMAL ENDING** — 교훈이 코드 밖에 남지 않았다.

</details>

<details>
<summary>&nbsp;&nbsp;&nbsp;🅲-2 재발 방지 가드를 넣고, 교훈을 규칙 파일로 고정한다</summary>
<br/>

> 🛡 가드 적용 → 유실 0건. 규칙 파일 덕분에 AI도 다시는 같은 판단을 하지 않는다.
>
> 🏆 **TRUE ENDING** — 이게 제가 일하는 방식입니다.

</details>

</details>

### 3. Contribution Snake
<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ludin-lee/ludin-lee/output/snake-dark.svg"/>
  <img alt="contribution snake" src="https://raw.githubusercontent.com/ludin-lee/ludin-lee/output/snake.svg"/>
</picture>
</div>

<br/>

## 📊 Stats

<div align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=ludin-lee&show_icons=true&theme=github_dark&hide_border=true&count_private=true"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ludin-lee&layout=compact&theme=github_dark&hide_border=true&langs_count=8"/>
</div>

<br/>

## 🏅 Licenses

<div align="center">

| | 자격증 | 발급 기관 | 취득일 |
|:---:|---|---|:---:|
| <img src="https://img.shields.io/badge/-1BA0D7?style=flat-square&logo=cisco&logoColor=white" height="20"/> | **CCNP** (Cisco Certified Network Professional) | Cisco Systems | 2021.10 |
| 💻 | **정보처리기사** | 한국산업인력공단 | 2020.11 |
| 🐧 | **리눅스마스터 2급** | 한국정보통신진흥협회 (KAIT) | 2021.04 |
| 🌐 | **네트워크관리사 2급** | 한국정보통신자격협회 (ICQA) | 2021.01 |
| 🧠 | **MENSA** 회원 (IQ 상위 2%) | Mensa Korea | 2022.10 |

</div>

<br/>

<div align="center">

If you find my apps useful, a coffee goes a long way ☕<br/><br/>
<a href="https://buymeacoffee.com/ludin"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="42"></a>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:58a6ff,50:1f6feb,100:0d1117&section=footer" width="100%"/>

</div>
