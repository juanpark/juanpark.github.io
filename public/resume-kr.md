# 박정환 (Jeong Hwan Park | Juan)

**백엔드 & 인프라 엔지니어**

juanpark80@gmail.com | juanpark.github.io | linkedin.com/in/juanpark80

---

## 프로필

백엔드·인프라 엔지니어입니다. 웹툰 플랫폼 Lokma를 2026년 12월 서비스 종료 시점까지 단독으로 맡아 레거시 PHP/Drupal 백엔드를 Spring Boot로 재구축하고 iOS/Android 앱과 클라우드 인프라를 함께 운영했습니다. 무중단 운영을 유지하며 인프라 비용을 39% 절감했습니다. 신규 기능도 중요하지만 서비스 안정성과 운영 효율을 우선합니다.

최근에는 기업 고객을 위한 슬랙 기반 AI 도구를 Python/FastAPI로 개발하며 RAG 파이프라인과 MCP 서버를 직접 구현했습니다. Terraform/Ansible로 인프라를 코드화하고 Docker/Kubernetes 환경에서 CI/CD를 운영합니다.

다양한 사회 경험과 조직 운영을 거쳐온 만큼 구현부터 운영 레이어까지 책임지고 고민합니다. 한국어/영어 바이링구얼 실력과 여러 해외 업무 경험을 기반으로 글로벌 협업과 실무는 기본입니다.

---

## 기술 스택

**Backend:** Java, Spring Boot, Spring Security, Python, FastAPI, OAuth2, JWT, REST API, WebSocket, SSE  
**AI/LLM:** LangGraph, RAG, pgvector, OpenAI API, Claude API, LiteLLM  
**DevOps:** Docker, Kubernetes(EKS), Terraform, Ansible, Jenkins, GitHub Actions  
**Cloud:** AWS(EC2, RDS, S3, CloudFront, ALB, CloudFormation, Bedrock), GCP(Kubernetes, Firebase, Cloud Run)  
**Database:** MySQL, PostgreSQL, MongoDB, Redis  
**Monitoring / Testing:** Prometheus, Grafana, K6  
**Mobile:** Flutter(iOS / Android 앱 유지보수)

---

## 경력

### Lokma Studio — 플랫폼 엔지니어 (Platform Engineer)
*2025.06 – 2026.12 (서비스 종료) | 원격 근무*

iOS/Android 웹툰 플랫폼의 프로덕션 운영 전반 단독 담당

- **백엔드:** 두 앱이 쓰던 레거시 PHP/Drupal API를 43개 엔드포인트 Spring Boot API로 재구축해 Cloud Run에서 운영
- **모바일:** 두 앱을 신규 API로 단계적으로 마이그레이션 (Strangler Fig)하고 2026년 8월 양대 스토어에 정식 출시
- **어드민:** React/TypeScript 어드민을 구축해 Drupal에서 하던 운영 업무 일부를 이전
- **비용:** 인프라 비용 39% 절감 ($570 → $347/월)
- **안정성:** iOS 결제 모듈 복구, Kubernetes 존 설정 오류로 인한 장애 진단·해결

**기술 스택:** Java, Spring Boot, Flutter, React, TypeScript, MySQL, GCP(Cloud Run, Cloud SQL, GKE), Cloudflare, Firebase

*🔗 [iOS App Store](https://apps.apple.com/us/app/lokma-webtoon/id1643417039) • [Google Play](https://play.google.com/store/apps/details?id=com.lokmastudio.android) • [lokmastudio.com](https://lokmastudio.com)*

### Slough / Slough Align — 백엔드 & AI 개발자
*SoftSquared(Gridge) 계약 개발 2026.03 – 2026.05 | CMC 프로젝트 2025.12 – 2026.03*

SoftSquared(Gridge) 의뢰로 개발한 슬랙 기반 AI 툴. CMC 액셀러레이터 프로젝트로 시작해 유료 계약 개발로 확장.

- **파이프라인:** LangGraph·pgvector·GPT-4o 기반 RAG·페르소나 파이프라인과 2단계 검색 엔진 구축
- **MCP 서버:** Java·Spring AI·pgvector 기반 MCP 서버 구축. 구조화된 팀 메모리를 AI 에이전트에 제공, API 키 인증과 330개 이상 테스트
- **프로덕션:** MVP 출시 — 58개 엔드포인트, Claude + GPT-4o (LiteLLM), AWS(CloudFormation IaC)·GitHub Actions
- **CMC:** 1기 부울경(BUG) 코호트, 데모데이 우수상

**기술 스택:** Python, FastAPI, LangGraph, pgvector, OpenAI, Claude, LiteLLM, Java 21, Spring AI, MCP, PostgreSQL, Redis, Celery, Slack Bolt, AWS, GitHub Actions

---

## 주요 프로젝트

### MYCE — 박람회 운영 통합 플랫폼
*기술 아키텍트 & 인프라 리드 | 8인 팀*

박람회 예약·결제·정산·AI 상담을 아우르는 풀스택 SaaS 플랫폼. 인프라 설계와 DevOps 구축 담당.

- **인프라 100% 코드화 (Terraform + Ansible):**
AWS 리소스(VPC, EKS, RDS, S3, CloudFront, ALB, IAM) 완전 모듈화 및 자동화.
terraform apply 한 줄로 동일 환경 재현 가능.

- **GitHub Actions 기반 CI/CD 파이프라인:**
백엔드(EKS)와 프론트엔드(S3 + CloudFront) 자동 빌드·배포.
Jenkins 대비 연간 120달러 비용 절감, 유지보수 부담 제로화.

- **AI 챗봇 및 OAuth 스케일링 문제 해결:**
AWS Bedrock Nova Lite 기반 상담 기능 구현,
Redis 세션 스토리지로 OAuth2 수평 확장 안정화.

- **기술 문서화 및 협업 환경 구축:**
100페이지 이상의 개발자용 기술 가이드 작성.
MySQL + MongoDB + Redis 멀티 데이터소스 구조 설계.
AWS → GCP 이전 계획 수립(예상 비용 98.5% 절감).

**기술 스택:** Spring Boot 3.5, React, AWS EKS, Terraform, Ansible, GitHub Actions, Docker, MySQL, MongoDB, Redis, S3, CloudFront, Prometheus, Grafana, K6, AWS Bedrock

*🔗 [자세한 사례 보기](https://juanpark.github.io) • [발표자료 (PDF)](https://juanpark.github.io/pdfs/myce-presentation.pdf)*

---

### JobDam — 구직 매칭 플랫폼
*인증 및 풀스택 인프라 리드 | 팀 프로젝트*

- **이중 리포지토리 CI/CD 구축:**
Jenkins를 이용해 백엔드(Maven + Docker → EC2)와 프론트엔드(Vite → NGINX) 파이프라인을 통합 관리.
NGINX 리버스 프록시 구성(/api → Spring Boot, / → React).

- **OAuth2 + JWT 인증 시스템 개발:**
Google, Kakao 로그인 통합.
Access/Refresh Token 기반 인증 구조 설계 및 CORS, 502, 세션 충돌 문제 해결.

**기술 스택:** Spring Boot 3.5, Spring Security, OAuth2, JWT, Java 21, React, Vite, Jenkins, Docker, AWS(EC2, RDS), MySQL 8, MongoDB Atlas, NGINX, Let's Encrypt, Prometheus, Grafana

*🔗 [자세한 내용](https://juanpark.github.io) • [백엔드 저장소](https://github.com/LionPay-LikeLion/jobdam) • [프론트엔드 저장소](https://github.com/LionPay-LikeLion/jobdam-frontend)*

---

## 고객 접점 · 조직 운영 경력

기술을 고객의 언어로 옮기는 일을 20년 가까이 해왔습니다. 통역장교로 기술 브리핑을 통역했고, 방산·의료·IT 전시회에서 해외 고객을 응대했으며, 약 60명 규모 조직을 총괄하며 직접 고객을 유치했습니다.

**주요 경험:**
- **COLAT — 상임이사 · 원장** (2019.02 – 2025.05): 약 60명 규모 교육 기업 총괄. 학부모 대상 기술 설명회를 직접 진행하며 신규 고객 유치를 주도. 규정·프로세스 설계 및 국제 협력 총괄
- **컨설팅 · 통번역** (2011–2019): 방산·의료·IT 전시회(KINTEX, COEX) 기술 통역 및 컨설팅. 해외 고객사와 국내 기업 간 기술 협상 지원
- **공군 통역장교** (2006–2009): 다국적 합동훈련 및 서울 ADEX 기술 브리핑 통역, 외국군 관계자 응대

**핵심 역량:**
- 한·영 기술 커뮤니케이션 — 엔지니어부터 경영진까지
- 고객 요구사항을 기술 과제로 구조화
- 조직 운영 및 의사결정 (약 60명 규모, 6년)

---

## 교육

**멋쟁이사자처럼 X 고용노동부 — 백엔드 개발자 부트캠프 (K-Digital Training)**
*2025.02 – 2025.08 | 대한민국*

- Java, Spring Boot, MySQL, MongoDB, Redis, Docker, AWS, CI/CD 등 실무 중심 6개월 집중 과정
- 4개의 프로덕션급 서비스 구축 및 자동화 배포

**서울대학교 경영학과 (B.B.A.)**
*1999 – 2005*

---

## 자격 및 수상

**자격증**
- Claude Certified Architect – Foundations (CCA-F) — Anthropic Education (2026)
- AWS Certified Cloud Practitioner (2025)

**수상**
- 멋쟁이사자처럼 2026 AI 바이브톤 — 테크리드 (2026.09), 대상
- Central Makeus Challenge (CMC) — 1기 부울경 코호트, 개발 파트, 팀 Slough.ai (2025.12 – 2026.03), 데모데이 우수상

---

## 추가 정보

**언어:** 한국어 / 영어 바이링구얼
**국적:** 대한민국
**근무 가능 시기:** 즉시 가능

**업무 스타일:**
- 철저한 문서화와 프로세스 중심의 협업
- 스스로 학습하고 문제 해결에 집착하는 개발자
- 기술팀과 비기술 조직 간 커뮤니케이션 조율 능력

*포트폴리오 및 블로그: [juanpark.github.io](https://juanpark.github.io)*
