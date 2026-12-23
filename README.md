# TRISO 공정 병목 분석 — 엑셀 작업창 추가 기능

엑셀 파일 `261223_TRISO_Cost_Model_HTML연동.xlsx`의 BottomUp · Inputs · Capital cost 시트와 연결된 작업창입니다.
엑셀이 원본이고, 작업창은 열 때와 그 시트들이 바뀔 때 값을 읽고, 작업창에서 고친 값은 해당 셀에 바로 씁니다.

## 파일
- `taskpane.html` — 작업창 페이지 (HTML 페이지 전체 + 엑셀 연결 코드)
- `manifest.xml` — 엑셀에 추가 기능을 등록하는 파일
- `assets/icon-*.png` — 아이콘

## 1. GitHub Pages에 올리기 (한 번)
1. GitHub에서 새 저장소 `triso-excel-addin`을 만듭니다 (Public).
2. 저장소 화면에서 Add file > Upload files로 `taskpane.html`, `manifest.xml`, `README.md`, `assets` 폴더를 올리고 Commit 합니다.
3. Settings > Pages > Build and deployment > Source: Deploy from a branch, Branch: main, 폴더: / (root) > Save.
4. 1–2분 뒤 `https://내아이디.github.io/triso-excel-addin/taskpane.html`이 열리는지 확인합니다.

## 2. manifest.xml 주소 바꾸기
메모장으로 `manifest.xml`을 열고 Ctrl+H로 `YOUR-GITHUB-ID`를 내 GitHub 아이디로 모두 바꿔 저장합니다 (4곳).

## 3. 엑셀에 등록하기 (Windows, 네트워크 공유 폴더 방식)
1. 예: `C:\TRISO_addin` 폴더를 만들고 `manifest.xml`을 넣습니다.
2. 폴더 오른쪽 클릭 > 속성 > 공유 탭 > 공유… > 나 자신 추가 > 공유. 표시되는 네트워크 경로(예: `\\내PC이름\TRISO_addin`)를 복사합니다.
3. 엑셀: 파일 > 옵션 > 보안 센터 > 보안 센터 설정 > 신뢰할 수 있는 추가 기능 카탈로그 > 카탈로그 URL에 네트워크 경로 붙여넣기 > 카탈로그 추가 > "메뉴에 표시" 체크 > 확인. 엑셀을 완전히 닫았다가 다시 엽니다.
4. `261223_TRISO_Cost_Model_HTML연동.xlsx`를 열고 홈 > 추가 기능 > 추가 기능 더 보기(또는 내 추가 기능) > 공유 폴더 > "TRISO 공정 병목 분석" > 추가.

## 쓰는 법
- 작업창 맨 위 초록 막대에 "엑셀 연결됨"과 엑셀 쪽 병목 · OCC · 제조원가가 보이면 연결된 것입니다.
- 작업창에서 공정 값(배치용량, 소요시간, OEE, 운전 유형, 설치 대수), 운전 조건, 물질 환산 계수, 장비 단가를 고치면 해당 셀에 바로 들어갑니다.
  - 공정 값 → BottomUp Z–AD열, 운전 조건 → BottomUp E7 · E8 · E9 · E13, 목표 생산량 → Inputs B5
  - 물질 환산 계수 → BottomUp B16–B36, 장비 단가 · 이름 · 구분 · 공정 → Capital cost A · B · Q · P열
  - BottomUp B3(HTML 연동)이 "사용"이면 처음 쓸 때 "안 함"으로 바뀝니다 (CSV 연동 대신 이 작업창 값을 씀).
- 엑셀에서 BottomUp · Inputs · Capital cost를 고치면 작업창이 다시 읽습니다.
- 작업창의 ② 장비 목록은 Capital cost 시트 행을 그대로 보여 줍니다. 장비 추가 · 삭제와 "전체 기본값 복원" · "입력값 불러오기"는 작업창에서 숨겼습니다 (엑셀에서 하세요).
- ④ 재료비 목록은 엑셀에 없는 값이라 작업창(브라우저 저장소)에만 저장됩니다.
