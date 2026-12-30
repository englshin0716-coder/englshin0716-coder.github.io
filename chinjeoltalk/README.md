# 우리 가게 친절톡 v1.0

매장 직원의 소개·응대·평가를 QR 코드 하나로 연결하는 모바일 웹 앱입니다. 단일 HTML 파일(`index.html`)로 동작하며 GitHub Pages에서 바로 열립니다.

## 바로 열기

- 기본 주소: https://englshin0716-coder.github.io/chinjeoltalk/
- 직원 1 · 테이블 1: https://englshin0716-coder.github.io/chinjeoltalk/?staff=s1&table=1
- 직원 2 · 테이블 3: https://englshin0716-coder.github.io/chinjeoltalk/?staff=s2&table=3

## 주소 규칙

| 주소 | 용도 |
| --- | --- |
| `/` | 사장님(관리) 화면 — 직원 소개, 응대 요청, 평가 통계, QR 코드 |
| `/?staff=s2&table=3` | 손님 화면 — 해당 직원 소개 카드와 평가·호출 버튼 |
| `/?mode=rate&table=3` | 매장 공용 평가 |

- `staff` 값은 직원 ID(`s1`, `s2`, `s3` …), `table` 값은 테이블 번호입니다.
- 관리 화면의 `QR 코드` 탭은 배포된 주소를 자동으로 채워 넣고, 인쇄용 QR 카드 PNG를 내려받을 수 있습니다.

## 데이터 저장

- 입력 내용은 그 브라우저의 `localStorage` / IndexedDB에 저장됩니다. 서버로 보내지 않습니다.
