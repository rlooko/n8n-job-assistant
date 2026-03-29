# 🔧 트러블슈팅

## 자주 발생하는 문제

### 1. Notion API 403 에러

**증상:** "Could not load data" 또는 403 Forbidden

**원인:** Notion Integration이 DB에 연결되지 않음

**해결:**

1. Notion DB 페이지 열기
2. 우측 상단 "..." → 연결 → Integration 선택
3. 워크플로우 다시 실행

---

### 2. OpenAI API 429 에러

**증상:** "Rate limit exceeded"

**원인:** API 호출 한도 초과

**해결:**

- 잠시 대기 후 재시도
- OpenAI Usage 페이지에서 한도 확인
- n8n Retry 설정 추가

---

### 3. 카카오톡 알림이 안 옴

**증상:** 워크플로우는 성공인데 알림 없음

**원인:** Refresh Token 만료 (보통 2달)

**해결:**

1. 카카오 OAuth 재인증
2. 새 Refresh Token 발급
3. 워크플로우에서 토큰 업데이트

---

### 4. Cloudinary 이미지 업로드 실패

**증상:** 사진이 깨진 링크로 표시

**원인:** Upload Preset 설정 오류

**해결:**

1. Cloudinary → Settings → Upload
2. Upload Presets에 "blog_upload" 존재하는지 확인
3. Signing Mode: "Unsigned"로 설정

---

### 5. Discord 메시지가 잘림

**증상:** 분석 결과가 중간에 끊김

**원인:** Discord 메시지 2000자 제한

**해결:** Code 노드에서 1900자 단위로 자동 분할 처리됨 (이미 구현)

---

### 6. Notion 블록 저장 시 일부 누락

**증상:** 글 뒷부분이 저장 안 됨

**원인:** Notion API 한 번에 100블록 제한

**해결:** 블록 생성 노드에서 100개씩 청크 분할 처리됨 (이미 구현)

---

### 7. 네이버 검색광고 API 서명 오류

**증상:** "Invalid signature" 에러

**원인:** HMAC-SHA256 서명 생성 실패

**해결:**

- Secret Key에 `==` 패딩이 포함되어 있는지 확인
- timestamp가 밀리초 단위인지 확인

---

### 8. n8n 워크플로우 Import 후 빨간 에러

**증상:** 노드마다 빨간 경고 표시

**원인:** Credential이 연결되지 않음 (정상)

**해결:**

1. 각 노드 클릭
2. "Create New Credential" 선택
3. API Key 입력 후 저장
4. 모든 노드에 대해 반복
