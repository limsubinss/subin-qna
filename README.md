# 숙빈 강의 수강생 익명 Q&A

수강생이 로그인 없이 익명으로 질문을 남기고, 답변을 모아 보는 모바일 페이지입니다.

- 페이지: https://limsubinss.github.io/subin-qna/
- 질문은 Google Form으로 접수되어 Google Sheet(`숙빈 수강생 익명 Q&A`)에 쌓이고, 이 페이지가 그 시트를 읽어 표시합니다.
- `index.html` 단일 파일(외부 라이브러리 없음)로 동작합니다.

## 🔑 강사 모드 (모바일 답변)

- 페이지 오른쪽 위 `🔑 강사` → 비밀번호 4자리 입력 → 강사 모드 ON (`0513`)
- 강사 모드에서는 질문 카드마다 큰 답변 입력창과 `[답변 저장]` / `[답변 수정]` 버튼이 생깁니다.
- 저장하면 Apps Script 웹앱이 시트 `설문지 응답 시트1`의 D열(`답변내용`)에 기록하고, 페이지가 시트를 다시 읽어 `답변 완료`로 표시합니다.
- 같은 기기에서는 강사 모드가 유지되며, `나가기`로 해제합니다. 답변을 쓰는 중에는 자동 새로고침이 입력을 지우지 않습니다.

### 연결 정보

- Apps Script 프로젝트: `숙빈 Q&A 강사 답변 저장` (시트에 바인딩, seong951129123@gmail.com)
- 배포: 웹 앱 · 실행 주체 `나` · 액세스 `모든 사용자` · `/exec` 주소는 `index.html`의 `API_URL` 상수
- 요청 본문(JSON, `Content-Type: text/plain`): `{ pin, row, question, ts, answer }`
  → 응답 `{ ok: true, row }` 또는 `{ ok: false, error }` (`invalid_pin`, `empty_answer`, `row_not_found`, `server_error`)
- 행 찾기: `row` + `question` 일치 → `ts`(타임스탬프) ±90초 + `question` 일치 → `question` 일치 순으로 확인합니다.

### 수정할 때

1. 시트 → 확장 프로그램 → Apps Script 에서 코드를 고친 뒤 `배포 → 배포 관리 → 수정 → 새 버전`.
2. `index.html` 을 고쳐 커밋하면 GitHub Pages가 자동으로 다시 배포합니다.
