# ⚙️ 설치 가이드

## 1. n8n 설치

### Docker로 설치 (권장)

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n
```

브라우저에서 `http://localhost:5678` 접속

---

## 2. 워크플로우 Import

1. n8n 좌측 메뉴 → **Workflows**
2. 우측 상단 **"..."** → **Import from File**
3. `workflows/` 폴더의 JSON 파일 선택
4. 각 노드의 Credential 설정 (아래 참고)

---

## 3. API Key 발급 가이드

### Notion API

1. https://www.notion.so/my-integrations 접속
2. **"New integration"** 클릭
3. 이름 입력 → Submit
4. **Internal Integration Token** 복사
5. Notion DB 페이지에서 **"..."** → **연결** → 만든 Integration 추가

> ⚠️ Integration을 DB에 연결하지 않으면 403 에러가 발생합니다.

---

### OpenAI API

1. https://platform.openai.com/api-keys 접속
2. **"Create new secret key"** 클릭
3. 키 복사 (한 번만 보여줌! 반드시 저장)

---

### Discord Bot

1. https://discord.com/developers/applications 접속
2. **"New Application"** → 이름 입력
3. **Bot** 탭 → **"Add Bot"**
4. **Token** 복사
5. **OAuth2** → **URL Generator**
   - Scopes: `bot` 선택
   - Bot Permissions: `Send Messages`, `Read Message History` 선택
6. 생성된 URL로 서버에 봇 초대

---

### 카카오 API

1. https://developers.kakao.com 접속
2. **애플리케이션 추가**
3. **REST API 키** 복사
4. **카카오 로그인** → **동의항목** 설정
5. **OAuth 인증**으로 refresh_token 발급

> ⚠️ Refresh Token은 약 2달 후 만료됩니다. 만료 시 재인증 필요.

---

### 네이버 검색광고 API

1. https://searchad.naver.com 접속
2. **도구** → **API 사용 관리**
3. **Access Key**, **Secret Key**, **Customer ID** 복사

---

### Cloudinary

1. https://cloudinary.com 가입
2. **Dashboard**에서 **Cloud Name** 확인
3. **Settings** → **Upload** → **Upload Presets**
4. **"Add upload preset"** 클릭
   - Preset name: `blog_upload`
   - Signing Mode: **Unsigned**
   - 저장

---

## 4. n8n Credential 설정

워크플로우 Import 후 각 노드에 빨간 경고 표시가 뜹니다.

1. 빨간 경고 표시가 있는 노드 클릭
2. **"Create New Credential"** 선택
3. 발급받은 API Key 입력
4. 저장
5. 모든 노드에 대해 반복

---

## 5. Notion DB 설정

### 일상 블로그 DB 속성

| 속성명      | 타입         | 설명                               |
| ----------- | ------------ | ---------------------------------- |
| 제목        | Title        | 블로그 글 제목                     |
| 카테고리    | Select       | 맛집 / 카페 / 화장품 / 호텔 / 기타 |
| 상태        | Status       | AI 작성대기 / 작성완료             |
| 브랜드      | Text         | 브랜드 또는 상호명                 |
| 제품명      | Text         | 제품명                             |
| 방문지/장소 | Text         | 위치 또는 지역                     |
| 내용        | Text         | 직접 경험 메모 (AI가 참고)         |
| 구매가격    | Number       | 가격                               |
| 평점        | Number       | 1~5점                              |
| 특징        | Multi-select | 특징 태그                          |
| 태그        | Multi-select | 해시태그                           |
| 사진        | Files        | 블로그용 사진                      |
| 웹검색      | Checkbox     | 웹검색 사용 여부                   |

### 일상 블로그 메뉴 DB 속성 (맛집/카페용)

| 속성명   | 타입     | 설명                  |
| -------- | -------- | --------------------- |
| 메뉴명   | Title    | 메뉴 이름             |
| 가격     | Number   | 메뉴 가격             |
| 후기메모 | Text     | 맛/느낌 메모          |
| 평점     | Number   | 1~5점                 |
| 추천여부 | Checkbox | 추천 메뉴 여부        |
| 블로그   | Relation | 일상 블로그 DB와 연결 |

### 기술 블로그 DB 속성

| 속성명             | 타입         | 설명                                          |
| ------------------ | ------------ | --------------------------------------------- |
| 제목               | Title        | 글 제목                                       |
| 카테고리           | Select       | Backend / DevOps / Infra / DB / Network 등    |
| 상태               | Status       | AI 리뷰 요청 / 심화학습 / 최종검토 / 발행대기 |
| 난이도             | Select       | 입문 / 중급 / 심화                            |
| 내가 쓴 초안       | Text         | 공부한 내용 초안                              |
| AI 피드백          | Text         | AI 멘토 리뷰 결과 (자동 저장)                 |
| AI 심화질문        | Text         | 심화 질문 (자동 저장)                         |
| 관련 기술          | Multi-select | 관련 기술 태그                                |
| 태그               | Multi-select | 블로그 태그                                   |
| 시리즈             | Select       | 시리즈명                                      |
| 시리즈 순서        | Number       | 몇 번째 편                                    |
| 참고 자료          | URL          | 참고 링크                                     |
| Tistory 카테고리ID | Number       | Tistory 카테고리 번호                         |

---

## 6. 설정 완료 체크리스트

```
□ n8n 설치 및 실행
□ 워크플로우 JSON Import
□ Notion Integration 생성 + DB 연결
□ Notion DB 속성 설정 (일상/기술/메뉴)
□ OpenAI API Key 발급
□ Discord Bot 생성 + 서버 초대
□ 카카오 API 설정 + Refresh Token 발급
□ 네이버 검색광고 API Key 발급
□ Cloudinary 설정 + Upload Preset 생성
□ n8n에서 모든 Credential 연결
□ 테스트 실행
```
