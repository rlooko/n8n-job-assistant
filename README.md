# 🤖 n8n Automation Projects

n8n + OpenAI 기반 자동화 프로젝트 모음

---

## 📌 프로젝트 목록

### 1. 📝 Notion 기반 블로그 글 작성 보조 시스템

Notion을 허브로 활용하여 AI가 블로그 글 작성을 도와주는 시스템입니다.

> ⚠️ Tistory와 Naver Blog 모두 AI 자동 발행을 차단하고 있어,
> **최종 발행은 직접 확인 후 수동으로 진행**합니다.

#### 🍽️ 일상 블로그 (Naver Blog용)

Notion DB에 방문 정보를 입력하면 AI가 블로그 글 초안을 자동 생성하고,
완성된 글을 Notion 페이지 본문에 저장한 뒤 카카오톡으로 알림을 보냅니다.

**흐름:**
Notion DB에 정보 입력 (카테고리/브랜드/사진/메모 등)
↓
상태를 "AI 작성대기"로 변경
↓
[자동] 카테고리별 맞춤 프롬프트 생성 (맛집/카페/화장품/호텔)
↓
[자동] 네이버 SEO 키워드 자동 수집 (자동완성 + 검색광고 API)
↓
[자동] AI가 사진 분석 후 글 중간에 자연스럽게 배치
↓
[자동] AI 블로그 글 생성 → Notion 본문에 저장
↓
[자동] 카카오톡 알림 ("글 완성됐어요! 확인해주세요")
↓
🧑 직접 Notion에서 확인 → 네이버 블로그에 수동 발행

### 📸 실행 화면

#### 워크플로우 전체 구조
![일상 블로그 워크플로우](screenshots/blog-daily/blog-workflow-full.jpg)

#### Notion DB
![일상 블로그 DB](screenshots/blog-daily/notion-db-daily.jpg)

#### 메뉴 DB (맛집/카페용)
![메뉴 DB](screenshots/blog-daily/notion-db-menu.jpg)

#### AI가 생성한 글 (Notion에 저장된 결과)
![생성 결과](screenshots/blog-daily/notion-result-daily.jpg)

#### 카카오톡 완료 알림
![카카오톡 알림](screenshots/blog-daily/kakao-notification.jpg)

**주요 기능:**

- 카테고리별 맞춤 프롬프트 (맛집/카페/화장품/호텔/기타)
- 메뉴 DB 연동 (맛집/카페 - 메뉴별 가격, 평점, 추천여부, 후기메모)
- 네이버 SEO 키워드 자동 수집 (자동완성 API + 검색광고 API 검색량 분석)
- OpenAI Vision으로 사진 분석 → 글 문맥에 맞는 위치에 자동 배치
- Cloudinary 이미지 업로드 (Notion 임시 URL → 영구 URL 변환)
- 웹 검색 연동 (매장 기본정보 자동 조사)
- 예약 발행 대기 (발행일 설정 시 해당 시점까지 대기 후 알림)
- 카카오톡 완료 알림

#### 💻 기술 블로그 (Tistory용)

내가 공부한 내용을 초안으로 작성하면, AI가 **시니어 개발자 멘토 역할**로
리뷰와 심화 학습 가이드를 제공합니다.

단순히 글을 대신 써주는 게 아니라,
**내가 놓친 부분을 짚어주고, 더 깊이 공부할 수 있도록 도와주는 학습 보조 시스템**입니다.

**흐름:**
Notion에 공부한 내용 초안 작성
↓
상태를 "AI 리뷰 요청"으로 변경
↓
[자동] AI 멘토가 초안 리뷰

- 팩트체크 (틀린 부분 지적, 답은 안 알려줌)
- 빠진 내용 (이것도 다뤄야 글의 깊이가 올라감)
- 설명 개선 제안
- 심화 질문 3개 (스스로 찾아보게 유도)
- 현재 이해도 평가
  ↓
  피드백 보고 추가 공부 + 초안 수정
  ↓
  상태를 "최종검토"로 변경
  ↓
  [자동] AI가 수정된 초안을 기술 블로그 글로 다듬기
- 작성자 본인의 톤 유지 (AI가 쓴 느낌 ❌)
- HTML 형식으로 변환 (Tistory 발행용)
- Notion 본문에 최종본 저장
  ↓
  직접 Notion에서 최종 확인 → Tistory에 수동 발행

### 📸 실행 화면

#### 워크플로우 전체 구조
![기술 블로그 워크플로우](screenshots/blog-tech/tech-workflow-full.jpg)

#### Notion DB
![기술 블로그 DB](screenshots/blog-tech/notion-db-tech.jpg)

#### AI 멘토 리뷰 결과
![AI 리뷰](screenshots/blog-tech/notion-ai-review.jpg)

#### AI 심화 질문
![심화 질문](screenshots/blog-tech/notion-ai-questions.jpg)


**AI 멘토 리뷰 특징:**

- 카테고리별 전문가 역할 자동 설정
  - Backend → 시니어 백엔드 엔지니어
  - DevOps → 시니어 DevOps 엔지니어
  - DB → 시니어 DBA 등
- 난이도별 리뷰 깊이 조절 (입문/중급/심화)
- **답을 바로 알려주지 않음** → "이 부분을 다시 확인해보세요. 힌트: \_\_\_" 방식
- 심화 질문은 실무 시나리오 기반으로 출제
- 시리즈 글 지원 (이전편 연결 + 다음편 예고)

---

### 2. 💼 Discord 이력서 분석봇

Discord에서 이력서를 업로드하면 AI가 자동으로 종합 분석해주는 봇

**흐름:**
Discord에서 /이력서 + 파일 업로드 (PDF/Excel/텍스트)
↓
[자동] 파일 타입 감지 → 텍스트 추출
↓
[자동] AI 종합 분석 (10가지 항목)
↓
[자동] Discord 채널로 결과 전송


**분석 항목:**

1. 이력서 첫인상 (3초 느낌)
2. 강점 3가지
3. 보완할 점 3가지
4. 이력서 작성 피드백
5. 추천 지원 회사 유형
6. 예상 연봉 범위
7. 기술 스택 피드백
8. 차별화 전략
9. 당장 해야 할 일 (우선순위별)
10. 종합 점수

**지원 파일 형식:** PDF (.pdf) / Excel (.xlsx, .xls) / 텍스트 직접 입력

### 📸 실행 화면

#### 워크플로우 전체 구조
![이력서 분석 워크플로우](screenshots/discord-bot/discord-workflow-full.jpg)

#### Discord 입력 화면
![입력 화면](screenshots/discord-bot/discord-input.jpg)

#### 분석 결과
![분석 결과 1](screenshots/discord-bot/discord-result-1.jpg)
![분석 결과 2](screenshots/discord-bot/discord-result-2.jpg)
![분석 결과 3](screenshots/discord-bot/discord-result-3.jpg)
![분석 결과 4](screenshots/discord-bot/discord-result-4.jpg)
![분석 결과 5](screenshots/discord-bot/discord-result-5.jpg)

---

## 🔧 기술 스택

| 기술                                 | 용도                                 |
| ------------------------------------ | ------------------------------------ |
| **n8n** (셀프 호스팅)                | 워크플로우 자동화 엔진               |
| **OpenAI API** (GPT-4o-mini, GPT-4o) | AI 글 생성 / 멘토 리뷰 / 이력서 분석 |
| **OpenAI Vision**                    | 사진 분석 → 문맥 맞는 위치에 배치    |
| **OpenAI Web Search**                | 매장/제품 기본정보 자동 조사         |
| **Notion API**                       | 콘텐츠 허브 (글 관리, 상태 관리)     |
| **Discord Bot API**                  | 이력서 분석 인터페이스               |
| **Naver 검색광고 API**               | SEO 키워드 검색량 분석               |
| **Naver 자동완성 API**               | 트렌드 키워드 수집                   |
| **Kakao API**                        | 완료 알림 전송                       |
| **Cloudinary**                       | 이미지 영구 호스팅                   |
| **JavaScript**                       | 데이터 처리, HTML 변환, 블록 생성    |

---

## 📁 폴더 구조
```
n8n-automation-projects/
├── README.md
├── .gitignore
├── workflows/
│ ├── blog-publisher/
│ │ └── notion-blog-assistant.json ← 블로그 글 작성 보조
│ └── job-assistant/
│ └── resume-analysis-discord.json ← 이력서 분석봇
├── docs/
└── screenshots/
```

---

## 🚀 사용 방법

### 필수 조건

- n8n (셀프 호스팅 또는 클라우드)
- 각 서비스 API Key

### 워크플로우 Import

1. n8n 열기
2. Import Workflow 선택
3. `workflows/` 폴더의 JSON 파일 선택
4. 아래 플레이스홀더를 본인의 값으로 교체

### ⚙️ 설정이 필요한 항목

<details>
<summary>블로그 글 작성 보조 시스템</summary>

| 플레이스홀더                | 설명                       | 발급 방법                 |
| --------------------------- | -------------------------- | ------------------------- |
| `YOUR_NOTION_CREDENTIAL_ID` | n8n Notion 크리덴셜        | n8n에서 Notion 연동       |
| `YOUR_NOTION_DATABASE_ID`   | Notion DB ID               | Notion URL에서 확인       |
| `YOUR_NOTION_API_KEY`       | Notion Integration 토큰    | notion.so/my-integrations |
| `YOUR_OPENAI_API_KEY`       | OpenAI API 키              | platform.openai.com       |
| `YOUR_OPENAI_CREDENTIAL_ID` | n8n OpenAI 크리덴셜        | n8n에서 OpenAI 연동       |
| `YOUR_KAKAO_CLIENT_ID`      | 카카오 REST API 키         | developers.kakao.com      |
| `YOUR_KAKAO_CLIENT_SECRET`  | 카카오 Client Secret       | developers.kakao.com      |
| `YOUR_KAKAO_REFRESH_TOKEN`  | 카카오 리프레시 토큰       | OAuth 인증 후 발급        |
| `YOUR_NAVER_AD_API_KEY`     | 네이버 검색광고 Access Key | searchad.naver.com        |
| `YOUR_NAVER_AD_SECRET`      | 네이버 검색광고 Secret Key | searchad.naver.com        |
| `YOUR_NAVER_AD_CUSTOMER_ID` | 네이버 광고 고객 ID        | searchad.naver.com        |
| `YOUR_CLOUDINARY_NAME`      | Cloudinary Cloud Name      | cloudinary.com            |

</details>

<details>
<summary>이력서 분석봇</summary>

| 플레이스홀더                             | 설명                         | 발급 방법            |
| ---------------------------------------- | ---------------------------- | -------------------- |
| `YOUR_DISCORD_SERVER_ID`                 | Discord 서버 ID              | Discord 개발자 모드  |
| `YOUR_DISCORD_CHANNEL_ID`                | Discord 채널 ID              | Discord 개발자 모드  |
| `YOUR_DISCORD_BOT_CREDENTIAL_ID`         | n8n Discord 크리덴셜         | n8n에서 Discord 연동 |
| `YOUR_DISCORD_BOT_TRIGGER_CREDENTIAL_ID` | n8n Discord Trigger 크리덴셜 | n8n에서 Discord 연동 |
| `YOUR_OPENAI_CREDENTIAL_ID`              | n8n OpenAI 크리덴셜          | n8n에서 OpenAI 연동  |

</details>

---

## 💡 만든 이유

블로그 운영과 취업 준비 과정에서 반복적인 작업의 비효율을 느끼고 구축한 시스템입니다.

**일상 블로그:** 매번 SEO 키워드 검색하고, 사진 배치 고민하고, 글 구조 잡는 시간을 줄이고 싶었습니다. AI가 초안을 만들어주면 내 경험과 느낌을 더 담는 데 집중할 수 있습니다.

**기술 블로그:** 혼자 공부하면 놓치는 부분이 많습니다. AI 멘토가 "이 부분은 틀렸어요", "이것도 알아야 해요", "이건 왜 그런지 생각해보세요"라고 짚어주면 훨씬 깊이 있는 학습이 됩니다. 단순히 글을 대신 써주는 게 아니라, **더 잘 공부하고 더 좋은 글을 쓸 수 있게 도와주는 도구**입니다.

**이력서 분석:** 매번 ChatGPT에 상황 설명하는 것보다, 파일만 올리면 바로 분석해주는 게 훨씬 효율적입니다.

이 프로젝트를 통해 LLM API 연동, 프롬프트 엔지니어링, n8n 워크플로우 설계, 외부 API 통합을 실전으로 익혔습니다.

---

## 📌 개선 예정

- [ ] 면접 질문 생성기
- [ ] 자기소개서 자동 생성
- [ ] LangChain 연동
- [ ] 기술 블로그 시리즈별 연결 학습 로드맵

---

## 📝 관련 블로그

- (작성 예정)
