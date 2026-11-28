# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트

용돈기입장 앱. 개인이 컴퓨터 브라우저에서 수입·지출을 적고 잔액과 카테고리별 지출 비율을 확인한다. 문서, 화면 글자, 사용자와의 대화는 한국어를 쓴다.

- [PRD.md](PRD.md): 요구사항 기준 문서. 6번 "가정한 내용"(정렬 방향, 반올림, 전체 기간 계산 등)은 사용자가 요청한 것이 아니라 임시로 정한 값이다. 7번은 만들지 않는 범위다.
- [STEPS.md](STEPS.md): 뼈대 → 기능 → 디자인 → 점검 4단계. 한 단계를 마치면 해당 체크박스를 표시한다. 각 단계의 "확인"을 통과한 뒤 다음으로 넘어간다.

## 실행과 점검

빌드, 린트, 테스트 도구가 없다. `index.html`을 브라우저로 직접 열어(`file://`) 확인한다. Claude 앱의 파일 미리보기는 `data:` 주소라 localStorage가 동작하지 않으므로, 저장 기능은 `file://`이나 `http://localhost` 같은 실제 주소에서 시험한다. 이 PC에는 Node와 Python이 없고, 자동 점검은 헤드리스 Edge(`msedge.exe --headless=new --dump-dom`)에 별도 `--user-data-dir`을 주어 할 수 있다. 점검은 STEPS.md 4단계의 시험용 기록과 기대값(잔액, 비율)을 손으로 입력해 비교한다.

## 구조 제약

- HTML·CSS·JS를 모두 `index.html` 한 파일에 둔다. 파일을 나누거나 서버, 외부 라이브러리, CDN을 추가하지 않는다.
- 저장은 localStorage만 쓴다. 키는 `allowance-records`이고 `{ id, date, description, amount, type, category }` 배열이다. 형식을 바꾸면 이미 저장된 기록과 호환되어야 한다.
- 디자인은 PRD.md 5번을 따른다. 공책 느낌에 KB국민은행 웹의 색과 형태만 참고하며, 로고, 전용 서체, 상품 이름은 쓰지 않는다. 색은 `:root` 변수로 관리하고, `--negative`(빨강)는 마이너스 잔액과 안내 문구에 쓴다.
- 화면은 `records` 배열을 바꾼 뒤 `saveRecords()`와 `render()`로 전체를 다시 그린다. 사용자 입력은 `textContent`로만 넣는다.
- `select#type`의 값은 `income` / `expense`이고, 카테고리 값은 한글 문자열(`식비`, `교통`, `문화생활`, `기타`)이다. 비율 표시 자리는 `[data-category]` 속성이 같은 문자열로 연결되므로 함께 맞춰야 한다.
