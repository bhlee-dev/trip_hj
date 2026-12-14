# 여행경비 (trip_hj) — AI 작업 컨텍스트

**구조**: Firebase Hosting `trip-hj.web.app` (프론트, `index_travel.html` 단일 파일) + Firebase Auth (PIN 인증) + Firestore (DB) + GAS/Sheets (백업).
배포는 `git push origin main` → GitHub Actions 자동 배포. 비용 0원.
저장소는 **public** (github.com/bhlee-dev/trip_hj) — 시크릿·ID류는 절대 커밋하지 말 것.

형제 앱: balance_hj(가계부, GitHub Pages), snowball_hj(자산관리, Firebase Hosting). 앱 스위처로 상호 이동.

---

## ⚠️ 절대 건드리지 말 것 (실수 시 앱 즉시 파손)

### Auth 방식 — PIN + "00" suffix
입력 PIN 뒤에 `"00"`을 붙여 Firebase 이메일/비밀번호 인증 수행. 계정: `hj@ledger.com`(희) / `jeong@ledger.com`(정).
balance_hj와 동일 패턴이며 **가계부 내보내기 시 balance 재인증에도 같은 PIN을 사용**하므로, suffix 로직 변경 시 두 앱 모두 깨짐.

### Firestore 컬렉션 3종
`trips` / `trip_exchanges` / `trip_expenses`. 컬렉션명·필드명 변경 금지.
- trips: `{title, startDate, endDate, legs:[{name,currency}], currency, createdAt, exportedAt?, exportedAmount?}`
- trip_exchanges: `{tripId, currency, date, amountLocal, amountKRW, payer, createdAt}`
- trip_expenses: `{tripId, currency, date, category, detail, amountLocal, amountKRW, payer, createdAt}`

### 멀티 구간(나라/통화) 구조 — v3.0 / v3.1
한 여행 세트에 여러 나라(통화)를 기록. 핵심: **통화(currency)가 구간(leg)의 키** — 통화당 1구간.
- `trip.legs` = `[{name:'상하이', currency:'CNY'}, {name:'쿠알라룸푸르', currency:'MYR'}]`. 각 환전/지출 기록은 자신의 `currency`를 가짐.
- **마이그레이션 불필요(하위호환)**: `tripLegs(t)`는 `legs` 없으면 옛 `trip.currency`로 단일 구간 합성. `recCur(rec,t)`는 기록 `currency` 없으면 `trip.currency`로 폴백. 신규 여행은 `legs` + `currency:legs[0].currency`(폴백용) 둘 다 저장.
- **평균환율은 구간별**: `legAvgRate = 해당 통화 Σ amountKRW ÷ Σ amountLocal`. CNY와 MYR을 한 평균에 섞지 않음. 지출 KRW 환산도 구간 환율 사용.
- **KRW 구간 = 한국 사전 결제(항공·숙소 등 출국 전 원화 결제)**: rate 고정 1, 환전 개념 없음, `amountLocal===amountKRW`. 환전 탭 구간 칩에서는 KRW 제외(환전 대상 아님), 지출 탭에는 KRW 포함. **KRW는 방문국이 아님** — 홈/관리 배지(`tripCurBadge`)와 나라 수(`tripCountries`, "N개국")에서 제외. 해외 구간이 없으면 배지는 '국내'.
- UI: 새 여행 폼·수정 시트에 구간 에디터(`mg-legs`/`ed-legs`, 행 추가/삭제). 환전·지출 탭은 여행 선택 아래 **구간 칩 바**로 통화 전환. 기록 있는 구간은 수정 시 통화 변경/삭제 잠금(`_locked`).
- **v3.1 — 카드 목적 = "이 여행에서 KRW로 얼마 썼나(몇박 몇일/어디) 한눈에"**: 트래블월렛 잔액 표시 전면 삭제(`tripStats`에서 `wallet` 필드 제거). 홈 카드 = 총 지출(KRW) + 기간(`tripDuration`, N박N일) + 해외 나라 수. 상세는 총 지출이 맨 위 큰 숫자, 구간별은 현지지출·환전·가중평균환율 — 표현 방식은 v3.6 모노크롬(아래 "상세 화면 모노크롬" 절) 참고.
- **v3.1 — 상세에서 수정**: 상세 헤더 연필 버튼(`#detail-edit`)→`openEdit('trip', …)`(제목·날짜·구간 수정, 비행기표 구매일로 시작일이 잡힌 경우 날짜 교정 용도). 타임라인 지출 행 탭→`openEdit('expense', id)`. 기록 탭의 목록 탭→수정 로직과 동일 경험. 환전 수정은 기록 탭에서만(상세는 지출 중심).

### GAS 백업 — 토큰 검증 + text/plain
- `gasBackup()`은 `{action, token, data}`를 **`Content-Type: 'text/plain'`**으로 POST (GAS는 application/json 차단)
- GAS `doPost`는 Firebase ID 토큰을 `identitytoolkit accounts:lookup`으로 검증 (공유 시크릿 방식으로 되돌리지 말 것 — public repo라 노출됨)
- **tokeninfo 엔드포인트는 Firebase 토큰 검증 불가** — accounts:lookup 방식 유지
- 백업은 fire-and-forget: 실패해도 앱은 정상 (Firestore가 원본)
- RAW_TRAVEL 시트 `통화` 컬럼은 **맨 끝에 추가**(기존 행 열 정렬 유지). `addExchange`/`addTripExpense`가 `data.currency`를 끝에 append. 컬럼 순서 중간 삽입 금지.

### 가중평균환율 로직 (구간별)
지출의 원화 환산은 `구간(통화)별 Σ amountKRW ÷ Σ amountLocal` (`legAvgRate`). **해당 통화 환전 0건이면 그 통화 지출 저장을 차단**하는 가드가 있음 (sp-save) — 제거하면 KRW=0이 영구 기록되는 버그 재발. 단 **KRW 구간은 rate=1**이라 환전 가드 없이 직접 저장.

### 카드 배경 사진 — 날짜 시드 + 캐시 우선 (v3.3)
비용 0원 유지가 전제. 외부 사진 API 없음 — 사용자가 올린 사진을 리사이즈해 base64로 `trip_photos`에 저장(1280px/q0.5, 950KB 초과 거부). 비용 축은 **Firestore 무료 월 10GiB 다운로드** 하나뿐.
- **`applyCardBackgrounds`는 랜덤이 아니다**: `seedIdx('여행ID|오늘날짜')`로 고르는 결정론적 선택 — 하루 동안 같은 사진, 자정이 지나면 바뀜. `Math.random()`으로 되돌리지 말 것: `renderHome()`이 모든 저장·삭제 뒤에 불리므로(지출/환전 저장, 삭제 4곳, 여행 추가, 사진 업로드) 지출 한 건 저장할 때마다 전 카드 사진이 다시 뽑히는 버그가 재발한다. 상세에서 뒤로 스와이프 시 바뀌어 보이던 것도 같은 원인(`closeDetail`은 `renderHome`을 부르지 않음).
- **`fetchPhoto`는 캐시 우선**: `S.photoCache`(메모리) → `getDocFromCache`(IndexedDB) → `getDoc`(서버) 순. 사진 문서는 생성·삭제만 있고 **수정이 없어(불변)** 캐시가 낡을 수 없다. `getDoc` 단독으로 되돌리면 매 조회마다 ~0.7MB를 다시 받는다. `initializeFirestore`의 `persistentLocalCache` 설정이 이 동작의 전제 — 제거 금지.
- 메모리 캐시 적중 시 **동기로** 배경을 칠한다(프라미스 경유 시 `renderHome`의 `innerHTML` 교체와 겹쳐 한 프레임 깜빡임).
- 앱은 localStorage를 전혀 쓰지 않음 — 날짜 시드 방식이라 불필요.

**v3.4 — 상세에서 돌아올 때 카드가 깜빡이던 문제는 재렌더가 아니라 리페인트였다.** 브라우저 실측으로 확정: 상세를 여닫는 동안 `home-list`의 MutationObserver는 **0건**(`closeDetail`은 `renderHome`을 부르지 않고 `onSnapshot`도 없다). JS는 아무것도 안 하는데 브라우저가 레이아웃을 무효화 → 리페인트 → 사진을 다시 디코드해서 생긴 현상. 두 불변식:
- **`openDetail`/`closeDetail`에서 `#bottom-tabs`의 `display`를 토글하지 말 것**: `#detail-overlay`(z200·fixed·불투명)가 탭바(z100)를 이미 덮으므로 숨길 필요가 없다(실측 확인). 토글하면 `#app`/문서 높이가 64px 흔들려(**1722→1658→1722**) 여닫을 때마다 레이아웃 무효화 + 탭바 `backdrop-filter` 재합성이 일어난다. 전환 중 탭바 노출이 거슬리면 `display`가 아니라 `visibility:hidden`(레이아웃 불변)을 쓸 것.
- **카드 배경엔 원본이 아니라 축소본(`makeCardThumb`/`S.thumbCache`)을 쓸 것**: 저장본 1280×849를 그대로 배경에 쓰면 카드가 실제로 쓰는 픽셀의 3~6배를 디코드한다(**실측: 장당 4.1MB · 사진 9장이면 36.9MB, 디코드 55ms**). 그 양은 홈이 가려진 동안 브라우저 캐시에서 밀려나고, 다시 드러날 때 재디코드되며 깜빡인다. 폭 1080·3:1(≈1.55MB)로 줄여 원인을 없앤다 — 폭 1080은 폰(앱 폭 최대 600 CSS px × DPR 3) 기준 필요 최대치이고, `cover`가 어차피 같은 크롭을 하므로 **보이는 결과는 동일**. Firestore 저장본·수정 시트 썸네일은 건드리지 않으므로 비용도 그대로 0원.
  - `paintCardPhoto`는 축소본을 `decode()`로 미리 디코드한 뒤에 칠한다. 이 `await`을 빼면 교체하는 순간 배경이 한 프레임 비어 고치려던 깜빡임을 되레 만든다.

**v3.6.4 — 카드 사진은 화면 순서대로 한 장씩(대기열), 축소본은 '그려졌는지' 확인 후 사용.** 홈 화면에 새로 추가한 직후(기기 캐시 0) 사진이 한참 안 나오다 한꺼번에 뜨고, 도쿄 카드는 끝까지 검게 남던 문제(2026-12-14 실기기)의 원인과 불변식:
- **사진 용량 탓이 아니라 요청 방식 탓이었다.** 오늘 고른 카드 사진은 10장 · 합계 2.4MB(장당 110~365KB)다. 그런데 10장을 한꺼번에 `getDoc`하면 Firestore가 **한 묶음으로 돌려준다**(실서버 실측: 병렬 10건은 전부 150ms에 동시 도착, 10ms 간격으로 보내도 묶임. 순차는 46ms부터 장당 ~55ms). 그래서 느린 망에선 2.4MB를 다 받을 때까지 한 장도 안 보였고, 도착하면 10장의 디코드·축소가 한꺼번에 몰려 버벅였다.
- 그래서 `applyCardBackgrounds`는 직접 받지 않고 **`queueCardPhotos`에 화면 순서 목록을 넘긴다.** `runCardQueue`는 ① 기기에 있는 사진(`fetchPhoto(pid,{cacheOnly:true})`)을 먼저 한 바퀴 칠하고 ② 없는 사진을 서버에서 **한 번에 1건씩** 받는다(이번 장이 도착하는 즉시 다음 장을 요청해 축소본 만드는 동안 망이 놀지 않게). **병렬로 되돌리지 말 것** — 동시에 2건 이상 날아가면 다시 묶여 도착한다. 재렌더가 오면 `gen`이 바뀌어 새 목록으로 다시 돈다(예전엔 로딩 중 재렌더마다 10장을 또 받아 3배 다운로드, 결과는 버려진 카드에 칠해짐).
  - 실측(헤드리스 Chrome, CPU×4, 캐시 0, Firestore 묶음 도착을 재현한 전송 모델): 10Mbps — 첫 사진 2.45s → **0.50s**, 첫 화면 3장 3.2s → **1.14s**, 최장 긴 작업 174 → 96ms. 3Mbps — 첫 사진 7.3s → **1.0s**. 대가로 화면 아래 마지막 카드는 요청 왕복이 쌓여 0.3~0.75s 늦다(화면 밖이라 감수). 캐시 있는 재실행은 원본→축소본 두 번 칠하던 것이 축소본 한 번으로 줄어 마지막 카드 1.38s → 1.10s.
- **`drawCardThumb`의 α 검사를 빼지 말 것.** iOS는 `drawImage`를 오류 없이 건너뛸 때가 있고, 그러면 투명 캔버스가 JPEG로 인코딩되어 **완전히 검은 사진**이 되어 칠해진 채 남는다. 실기기 캡처의 도쿄 카드 픽셀(위 7.7·중간 5.3·아래 8.3)이 '검은 그림 + 카드 그라데이션(α .74→.42→.80)' 값과 일치했고, 같은 사진이 PC에선 정상이었다. 헤드리스에서 `drawImage` 1회 실패를 주입하면 예전 코드는 같은 픽셀값(7.0·5.3·8.3)의 검은 카드를 만든다. 지금은 가운데 줄 α가 255가 아니면 실패로 보고 300ms 뒤 한 번 더, 그래도 실패면 **원본으로 칠한다**(검은 카드보다 낫다). 그리기 전 `img.decode()`, 그린 뒤 `cv.width=0`(캔버스 메모리 즉시 반납)도 같은 목적.
  - 살아있는 `Image` 참조로 디코드를 붙잡는 방식(`pinDecoded`)은 **쓰지 않는다** — Blink의 디코드 캐시는 페인트에 묶여 있어 DOM 밖 Image로는 보장되지 않고, 성공해도 36.9MB를 계속 붙잡는다.

### 여행 메모 (메모 · 링크) — v3.5
여행당 큰 메모장 1개(게시판 아님). 계획·예약번호·링크를 자유롭게 적고, URL은 탭하면 새 탭으로 열린다.
- **저장 위치는 `trips` 문서의 `memo` / `memoUpdatedAt` / `memoBy` 필드** — 별도 컬렉션이 아니다. 컬렉션으로 분리하면 `firestore.rules`에 `match` 블록 추가 + 규칙 배포가 필요해지고(누락 시 permission-denied), `loadAll`에 쿼리가 하나 더 붙는다. 지금은 기존 trips 쿼리에 딸려와 **추가 읽기 0·오프라인 즉시 표시**다. 쓰기도 기존 `updateTrip()`을 그대로 쓴다. 세 필드 모두 선택적이라 옛 여행 마이그레이션이 필요 없다(`t.memo||''` 폴백).
- **메모 저장 경로에서 `renderHome()`을 부르지 말 것**: 홈 카드는 메모를 표시하지 않는데 호출하면 `applyCardBackgrounds`가 다시 돌아 카드 사진 깜빡임(v3.3/v3.4에서 잡은 버그)이 재발한다. `saveMemo`는 상세만 다시 그린다.
- **시트를 닫는 순간이 곧 저장이다**(`closeSheet`의 `id==='memo-overlay'` 분기 → `flushMemo`). 백드롭 탭·아래로 스와이프·뒤로가기 어느 쪽으로 닫아도 글이 사라지지 않는 게 목적이므로 "취소" 버튼을 만들지 말 것. 변경이 없으면 Firestore 쓰기도 하지 않는다(`val===base` 비교). 이 분기는 `if (!Nav.popping) { navBack(); return; }` 가드 **아래**에 있어야 popstate 경로에서 1회만 실행된다.
- **`linkify`는 `esc()`를 먼저 적용한 뒤 http/https만 매칭한다** — 순서를 바꾸거나(주입 위험) 스킴을 넓히지(`javascript:`) 말 것. 줄바꿈은 `<br>` 변환 없이 `.memo-body{white-space:pre-wrap}`이 처리한다.
- **메모 본문은 탭 대상이 아니다** — 편집 진입은 메모 섹션 머리의 `편집` 버튼(`#detail-memo-btn`)뿐. 본문을 탭 가능하게 만들면 링크 탭과 충돌한다.
- `initSheetGestures`의 무시 셀렉터에 **`textarea`가 포함돼야 한다**(`input,select,textarea`). 빼면 메모를 쓰다 손가락을 내릴 때 시트가 끌려 내려가 닫힌다.
- 접기/펼치기는 렌더 후 `scrollHeight > clientHeight` **실측**으로 판정한다(글자 수 추정 금지 — 줄바꿈·줄바꿈폭 때문에 빗나간다).
- **접힌 높이(`.memo-body.clamp`의 `max-height`)는 `line-height`의 정수배여야 한다.** 어긋난 만큼이 줄 상자의 half-leading(`(23.1−14)/2 = 4.55px`)을 넘으면 마지막 줄의 글자 윗부분이 노출돼 **가로로 반 잘린 줄**이 보인다. 실제로 `17em`(=238px)은 `238 ÷ 23.1 = 10.3줄`이라 나머지 7.0px > 4.55px → 11번째 줄이 잘려 보였다(2026-09-02 수정). 그래서 `calc(6 * 1.65em)`처럼 **줄 수 × line-height** 형태로 적는다 — 줄 수만 바꾸고 계산식은 유지할 것. 나머지가 4.55px 미만이면(6줄=138.6px→139px, 나머지 0.4px) 여백만 보이므로 안전하다.
- **페이드(`::after` height)는 짧게 잡지 말 것 — 넉넉해야 기능한다.** 현재 `calc(3 * 1.65em)`(아래 3줄 = 박스 중간부터). 이 그라데이션은 장식이 아니라 **"아래 내용이 더 있다"는 유일한 시각 신호**다. 글자가 또렷하게 끝나면 사용자는 그게 글의 끝이라고 읽고 `더보기`를 누르지 않는다. 2026-09-02에 6줄로 줄이면서 페이드도 24px(≈1줄)로 같이 줄였다가 "글이 명확히 보이면 아래 더 있다는 게 상상이 안 간다"는 피드백으로 되돌렸다. 접힌 줄 수를 바꾸면 이 3도 같은 비율로 함께 조정할 것.
  - 마지막 줄이 빈 줄인 메모에서는 페이드가 덮을 글자가 없어 효과가 약해 보인다 — 콘텐츠 의존이라 정상이며, 이걸 이유로 페이드를 더 키우지 말 것.
  - **페이드 끝색 = 메모 뒤 배경색.** v3.6부터 메모는 상자 없이 페이지(검정) 위에 놓이므로 `var(--bg)`로 끝난다. 메모를 다시 상자에 넣으면 끝색도 그 상자 색으로 함께 바꿀 것 — 어긋나면 글 아래에 회색 띠가 생긴다.
- `bindMemoViewport`: 키보드가 올라오면 하단 고정 시트의 `완료` 버튼이 가려지므로 `visualViewport.resize`에 맞춰 **입력창 높이만** 줄인다(메모 시트가 열려 있는 동안만, 닫을 때 인라인 높이 원복). 실측 확인: iPhone SE(보이는 높이 336px)까지 시트 전체가 들어간다.
- 동시 편집은 **last-write-wins**. 완화책으로 시트를 열 때 `refreshTripMemo`가 trip 문서 1건만 서버에서 다시 읽어 최신본을 기준으로 편집하게 한다(사용자가 이미 타이핑 중이면 건드리지 않음). onSnapshot을 도입할 이유는 아직 없다.
- **메모는 GAS/Sheets 백업 대상이 아니다**(사진과 동일 정책). 백업에 넣으려면 GAS 재배포가 필요하므로 기본은 제외.
- 홈 카드에는 메모 표시를 넣지 않는다 — 카드는 "총 지출 + 기간 + 나라 수"라는 v3.1 원칙 유지.

### 상세 화면 모노크롬 — v3.6
사용자 요청: "심플하고 정갈하게 모노크롬 젠 한 느낌". 이전 상세는 한 화면에 색이 6가지(파랑 버튼·링크·총지출 카드 + 카테고리 5색 점·알약·막대)였고, 카테고리 위로만 상자가 10개(총액 2·메모 1·구간당 3·사전결제 1)였으며, 내역 한 줄에 점·카테고리 알약·통화 알약·화살표가 겹쳐 있었다.
- **원칙: 색(hue)을 쓰지 않는다 · 상자 대신 여백과 가는 선(`--hair`) · 위계는 글자 크기와 흰색 농도로만.** 새 섹션에도 카드나 색 알약을 다시 들이지 말 것 — 한 곳만 색이 생겨도 전체 인상이 무너진다. (위험 표시용 `--danger`만 예외. 기록·환전 폼의 초록 힌트 `.form-hint.highlight`는 이번 범위 밖이라 그대로다.)
- **구성(위→아래)**: ① 총 지출 큰 숫자(`#sc-sp`, 카운트업) — 위에 날짜·N박N일·N개국, 아래에 환전 합계·한국 사전결제 ② 메모 ③ 나라별 — 구간당 **한 줄**(오른쪽 원화 지출, 아래 현지지출·평균환율·환전), 한국 사전결제도 한 줄 ④ 카테고리 — **누적 막대 1줄 + 범례**(금액순, 0원 생략) ⑤ 내역 N — 날짜 머리 오른쪽에 **그날 합계** ⑥ 가계부로 내보내기(외곽선 버튼 — 여행당 1회 기능이라 낮춤).
- **카테고리 회색 농도(`MONO_RANK`)는 카테고리가 아니라 금액 순위에 매긴다.** 색이 의미를 갖지 않게 하려는 것 — 카테고리별 고정 회색으로 바꾸면 사실상 색 코딩이 부활한다.
- **내역 행에 통화 라벨을 붙이지 않는다**: 금액(`88 MYR`)에 이미 통화가 있다. 원화 결제 기록만 보조줄에 `· 원화 결제`.
- **`renderDetailBody` 끝의 이벤트 연결이 기대하는 id를 유지할 것**: `sc-sp`, `detail-memo-btn`, `memo-body`/`memo-more`, `detail-filter-btn`, `export-btn`. 내역 행 `[data-edit-sp]`은 렌더마다 거는 게 아니라 `#detail-body`에 한 번 건 **위임 핸들러**(`bindDetailRows`)가 처리한다 — 나중에 덧붙는 행 때문(아래 "상세 열기·닫기 성능" 절).
- `.cpill`(카테고리 라벨)은 전역 중립 회색 — 기록 탭 목록도 같이 색이 빠졌다. 카테고리별 `.cpill-식비` 같은 색 규칙을 되살리지 말 것.
- 상세 전용 토큰(`--hair`, `--mono-1..5`)은 `#detail-overlay`에 스코프되어 있다. `:root`의 `--blue` 등 색 토큰은 남아 있지만 상세에서는 쓰지 않는다.

### firebaseConfig / BALANCE_CONFIG
클라이언트 노출은 Firebase 표준 — 삭제·변경 금지. `BALANCE_CONFIG`는 가계부 내보내기용 balance-hj 프로젝트 설정이며, 보조 앱은 `window._balApp`으로 메모이즈(`initializeApp(BALANCE_CONFIG,'balance')`) — 중복 초기화 시 duplicate-app 에러.

---

## 배포 절차

| 대상 | 방법 |
|---|---|
| 프론트 | `git push origin main` → GitHub Actions → trip-hj.web.app (1~2분) |
| GAS | `clasp push` → `clasp deploy -i <기존배포ID> -d "설명"` (배포 ID = GAS_URL의 AKfycb... 부분, **URL 유지 필수**) |

- **.claspignore 확인 필수**: sw.js/manifest.json/html/icons가 GAS에 push되면 백엔드 전체가 깨짐 (sw.js의 top-level `self` 참조 — balance에서 실제 발생)
- GAS 수정 전 `clasp pull`로 배포본과 로컬 일치 확인 (과거 불일치 사고)
- 새 OAuth 스코프 추가 시 편집기에서 `authorizeOnce()` 실행·승인 필요 (계정 단위, 사용자만 가능)
- `.clasp.json`은 gitignored — scriptId는 로컬에만

---

## 가계부 내보내기 (balance 연동)

`submitExport()`: balance-hj 보조 앱 + `inMemoryPersistence` + PIN 재인증 → balance `expenses` 컬렉션에 addDoc.
- 기록 형식: `{date, item, category:'여행/숙박', user, amount, memo, createdAt(ISO 문자열)}` — **balance 스키마를 따를 것** (balance_hj/CLAUDE.md 참고)
- user는 `'희'`/`'정'`만 사용 (`'희정'`은 balance 고정비 전용). 로그인한 사람(`S.currentUserName`)으로 귀속 — balance 스키마가 user를 요구하므로 trip이 공동지출이어도 이 한 줄 기록엔 희/정이 들어감(아래 "공동지출 정책" 참고).
- 내보내기 후 trip 문서에 `exportedAt`/`exportedAmount` 기록 — 중복 내보내기 시 버튼 라벨로 안내

---

## 공동지출 정책 — trip은 희/정 구분을 UI에 노출하지 않음

trip의 모든 지출은 **공동지출**로 취급. 사용자 피드백: "여행 앱에서는 모든게 공동 지출이야."
- **UI에서 결제자(희/정) 구분 없음**: 상세 필터 시트에 결제자 칩을 두지 않으며, 목록·상세 어디에도 payer를 표시하지 않는다. 신규 UI에 희/정 선택지를 추가하지 말 것.
- **데이터 구조는 그대로 유지(안전)**: 기록의 `payer` 필드(=로그인 사용자)는 계속 저장되고 GAS 백업/시트 컬럼·smartSync 비교에도 남는다. 화면에 안 보이는 메타데이터일 뿐이며, 제거하면 시트 동기화 churn·GAS 재배포가 필요하므로 건드리지 않는다.
- **로그인/인증은 희·정 계정 유지**: `hj@ledger.com`/`jeong@ledger.com` 2계정과 `S.currentUserName`은 인증·내보내기 귀속에 필요 — 제거 금지.
- **형제 앱은 희/정 유지**: balance(개인별 가계부)·snowball(자산 소유자)은 희/정 구분이 핵심이므로 그대로 둔다. 공동지출 정책은 **trip에만** 적용.

---

## UX 원칙

- **항상 다크모드**, CSS 변수 기반 타이포그래피 (balance 디자인 시스템 계승)
- 입력·수정·삭제는 모두 **바텀시트** (openSheet/closeSheet + 스와이프 닫기 initSheetGestures)
- **시트 z-index 동적 스태킹** (시트가 다른 시트 위에 겹쳐 떠도 안 가려지게):
  - `openSheet`가 열 때마다 `z-index = SHEET_Z_BASE(350) + 현재 열린 .sheet-overlay.show 개수`를 인라인으로 부여 → 새로 연 시트가 **항상 기존 시트 위**. `closeSheet`는 닫을 때 인라인 z-index를 초기화(다음 열림 때 재계산).
  - **왜**: 모든 `.sheet-overlay`가 CSS상 z-index 350으로 동일해, 겹치면 DOM 순서가 늦은 쪽이 위로 그려진다. 과거 사진 삭제 확인(`del-overlay`, DOM 앞)이 수정 시트(`edit-overlay`, DOM 뒤) 뒤에 가려져 "사진 눌러도 삭제 안 됨" 버그 발생. CSS 정적 z-index(예: `#del-overlay{z-index:360}`)는 임시방편 — 새 중첩 조합마다 또 깨지므로 **쓰지 말 것**. 동적 스태킹이 근본 해결책.
  - **close-before-open(balance/snowball 방식)을 쓰지 않는 이유**: trip엔 *수정 시트에서 사진 삭제 확인을 띄우고 → 삭제 후 수정 화면으로 복귀*하는 흐름이 있어, 여는 순간 기존 시트를 닫으면 편집 컨텍스트가 사라진다. 동적 z-index는 그 중첩 흐름을 보존하면서 가려짐만 제거한다.
  - **불변식**: 신규 시트는 반드시 `openSheet`/`closeSheet`를 거칠 것(직접 `classList.add('show')` 금지 — z-index 미부여로 가려짐). toast(z500)·pin(z9999)은 시트보다 위라 영향 없음(실사용 중첩은 최대 2단=350·351).
- **뒤로가기 제스처(3중)**: ① 헤더 '뒤로' 버튼 ② 상세 화면 **왼쪽→오른쪽 스와이프**(`initDetailSwipeBack`: dx>90px·수평 우세 판정 후 closeDetail) ③ iOS 네이티브 엣지 스와이프(History API — `Nav`/navPush/navBack/popstate). 단 **상세 화면에서는 ③을 막고 ②가 가장자리 스와이프까지 처리한다**(아래 '가장자리 가드'). 바텀시트는 **backdrop 탭** 또는 **아래로 스와이프**로 닫힘(각 오버레이에 `e.target===overlay` 핸들러 + initSheetGestures). 신규 시트 추가 시 backdrop 탭 핸들러도 함께 등록할 것.
- **상세 닫기 전환 — '잔상'·'버벅임'의 원인과 불변식** (v3.6.1, 헤드리스 Chrome에서 프레임 단위 실측):
  - **스와이프를 놓을 때 인라인 transform을 먼저 걷지 말 것.** 실제 닫기는 `history.back()` → `popstate`(비동기)에서 일어나므로, 그 사이 `.show`가 살아 있어 오버레이가 왼쪽(0)으로 되돌아가다 다시 오른쪽으로 꺾였다(실측 180→155→188px = '버벅임'). 지금은 `initDetailSwipeBack`이 손을 뗀 위치에서 인라인 전환으로 `translateX(100%)`까지 보내고, 닫힘이 끝난 뒤(`transitionend`+타이머)에만 인라인 값을 걷는다. `openDetail`도 인라인 값을 걷고 연다(닫히는 중에 다른 여행을 눌러도 정상).
  - **`touchcancel`은 닫지 않고 제자리로만 되돌린다.** 시스템(iOS 가장자리 뒤로가기)이 터치를 가져간 것이라 닫기는 그쪽 `popstate`의 몫 — 여기서도 닫으면 history가 두 단계 빠진다.
  - **`Nav.instant`: 앱 UI가 아닌 곳(OS·브라우저)에서 온 `popstate`는 애니메이션 없이 즉시 닫는다.** iOS 가장자리 스와이프는 OS가 전환을 다 보여준 뒤 `popstate`를 보내는데, 거기서 300ms 닫기를 또 돌리면 상세가 다시 나타나 오른쪽으로 빠져나갔다(= 오른쪽 잔상). 구분은 `navBack()`이 올리는 `Nav.uiPending` 카운터로 한다 — UI에서 닫을 땐 반드시 `navBack()`(또는 `closeDetail`/`closeSheet`)을 거칠 것, `history.back()` 직접 호출 금지. 시트도 같은 규칙(`closeSheet`의 `Nav.instant` 분기).
  - **가장자리 가드 — 상세에서 iOS 엣지 뒤로가기를 막는다** (v3.6.2): iOS 엣지 스와이프 제스처는 끝날 때 이전 화면 스냅샷을 덮어둔 채 잠시(<1초) 페이지 입력을 막는다 → 홈으로 나오자마자 스크롤·탭이 '얼어붙음'. **실기기(홈 화면 앱) 비교로 확정**(2026-12-13): 맨 가장자리 스와이프만 멈춤, 1~2cm 안쪽 스와이프(=앱 스와이프)·'뒤로' 버튼은 멈춤 없음 — 닫는 코드는 셋이 같으므로 원인은 iOS 제스처. 그래서 `initDetailSwipeBack`의 touchstart는 **`passive:false`**이고, 왼쪽 `EDGE`(30px) 안에서 시작한 터치를 `preventDefault` → iOS 제스처가 시작되지 않고 앱 스와이프가 처리한다.
    - **`passive:true`로 되돌리지 말 것**(preventDefault가 무시되어 멈춤 재발). 리스너 본문은 가볍게 유지 — 비수동 touchstart라 상세의 모든 터치가 이 리스너를 기다린 뒤 스크롤을 시작한다.
    - preventDefault는 그 터치의 **기본 click과 스크롤도 막는다**. 그래서 움직임 없는 탭은 `end()`가 `MouseEvent('click')`을 직접 보낸다('뒤로' 버튼은 x=16부터, 내역 행은 x=20부터라 가장자리 안에 걸친다). `el.click()`이 아니라 `dispatchEvent` — 대상이 버튼 속 SVG일 수 있다. 가장자리 30px 안에서 시작한 세로 스크롤은 안 되는 게 감수한 비용.
    - 시트·환전/기록 탭에서는 가드가 없어 iOS 엣지 뒤로가기가 그대로 동작한다(`Nav.instant`로 즉시 닫힘, 스냅샷 멈춤은 남을 수 있음). 그쪽엔 대체할 앱 스와이프가 없어 막지 않았다.
    - 헤드리스 Chrome 검증 시 주의: 막지 않은 수평 스와이프가 길면(≈200px+) Chrome 자체 '스와이프 뒤로'가 한 번 더 back을 해서 페이지를 벗어난다(앱의 `history.back()` 호출은 1회임을 확인). iOS에는 없는 동작이므로 테스트에서는 160px 이하로 끌 것.
  - **닫기 곡선 ≠ 열기 곡선.** CSS 전환은 '도착 상태'의 값을 쓰므로 `#detail-overlay`(닫힘) = `.26s cubic-bezier(.3,.4,.5,1)`, `.show`(열림) = `.3s cubic-bezier(.32,.72,0,1)`. 열기 곡선으로 닫으면 끝이 늘어져 오른쪽 16px 띠가 133ms 남는다(새 곡선 43ms). 한 줄로 합치지 말 것.
  - `#detail-header`에 `backdrop-filter`를 다시 넣지 말 것: 헤더는 본문과 겹치지 않는 flex 항목이라 흐릴 대상이 단색 배경뿐(보이는 효과 0) — 미끄러지는 매 프레임 필터 합성 비용만 든다.
- **상세 열기 성능 — 탭 후 '멈춘 듯한' 정지의 원인** (v3.6.1): 지출 130건 여행을 열면 탭 처리가 128~283ms(CPU×4) 메인 스레드를 막아, 그동안 화면이 멈췄다가 미끄러짐 없이 툭 나타났다(전환 시작 시각이 긴 작업 속에 찍혀 첫 프레임이 이미 90% 지점).
  - 1순위 원인은 **숫자 포맷**: `n.toLocaleString('ko-KR',…)`이 호출마다 `Intl.NumberFormat`을 새로 만들어 `fmtKRW`+`fmtLocal`만 55ms. 지금은 `NF_KRW`/`NF_LOCAL` 캐시(결과 문자열 동일 — 명세상 같은 함수). **`toLocaleString`으로 되돌리지 말 것**, 새 포맷 함수도 포맷터를 모듈 상수로 만들 것.
  - 2순위는 레이아웃: `openDetail`은 내역을 앞 `DETAIL_FIRST_ROWS`(20)건만 그리고 `#dt-tl-rest` 자리표시를 두었다가, 전환(300ms)이 끝난 뒤 `DETAIL_REST_DELAY`(340ms)에 나머지를 덧붙인다(`renderDetailBody(t,{firstRows})`가 덧붙이기 함수를 돌려줌). 그 사이 재렌더(저장·필터)나 닫힘이 있으면 덧붙이기는 버려진다(`_detailSeq`·`S.detailId` 확인). 저장·삭제·필터 후의 재렌더는 `opts` 없이 **한 번에 전부** 그린다(읽던 위치 보존). 나눠 그린 결과는 전체 렌더와 HTML까지 동일함을 확인했다.
  - 결과(CPU×4): 130건 여행 탭 처리 128~283ms → 42~70ms, 미끄러져 들어오는 전환이 보인다.
- **상세는 항상 맨 위에서 시작**: `openDetail`이 `#detail-body.scrollTop=0`을 한다. `renderDetailBody`의 `innerHTML` 교체만으로는 초기화되지 않아(새 내용도 충분히 길면 이전 스크롤 위치가 그대로 유효) 직전에 보던 여행의 위치가 남는다. **`renderDetailBody`가 아니라 `openDetail`에 둘 것** — 재렌더는 저장·삭제·필터 적용 후에도 불리므로, 거기서 초기화하면 읽던 자리를 잃는다. 오버레이가 아직 화면 밖(`translateX(100%)`)일 때 되돌리므로 튀어 보이지 않는다.
- **상세 일자별 지출 필터·정렬**: '내역 N' 섹션 머리의 `정렬·필터` 텍스트 버튼(`#detail-filter-btn`, 적용 중이면 흰 점 + 흰 글자 `.dt-tbtn.on`)→`#detail-filter-overlay` 시트. 필터=카테고리(다중 선택), 정렬=최신순(기본)/오래된순/금액↑/금액↓. 상태는 `S.detailFilter={sort,cats}`(결제자 차원 없음 — 공동지출). `openDetail`마다 초기화. 금액 정렬은 날짜 그룹 해제(평면 목록), 날짜 정렬은 날짜 그룹 유지. 적용 시 `renderDetailBody` 재호출. 카테고리(누적 막대)는 필터 영향 없는 전체 개요. 날짜 머리의 그날 합계는 **화면에 보이는(필터된) 행의 합**이다.
- **카테고리 칩은 텍스트만(이모지 없음)**: 기록·수정·필터 시트의 카테고리 칩(`sp-cat-chips`/`ed-cat-chips`/`df-cat-chips`)은 `식비·교통·숙박·관광·기타` 텍스트만. 5개 고정·고빈도 입력이라 드롭다운보다 칩(1탭·전체 보임)이 유리하다는 판단이며, 이모지는 시선 노이즈라 제거. 신규 칩에 이모지 추가 금지. (empty-state 아이콘 같은 장식용 이모지는 별개)
- **기록·환전 탭 기본 여행 선택** (`pickDefaultTrip`, v3.6): **오늘 진행 중인 여행 → 없으면 오늘과 날짜가 가장 가까운 여행**(다가올 여행, 또는 끝난 지 14일 이내인 여행 중). 후보가 없으면(전부 14일 넘게 지남) '— 여행을 선택해주세요 —'(value="") 상태로 둔다(`isTripRecent`). 사용자가 수동 선택한 값은 세션 동안 유지되지만 **앱을 새로 열면 다시 기본값**이다(저장 안 함).
  - **'시작일이 가장 늦은 여행'으로 되돌리지 말 것.** 2026-12 실측: 미리 만들어 둔 '27 상하이(2027-04)가 4일 뒤 출발하는 '26 시안을 가로챘다. 둘 다 CNY라 폼이 정상으로 보였고, '27 상하이엔 환전이 없어 "환전 먼저 기록" 오류 → 환전 탭도 '27 상하이가 기본 → 거기 환전을 넣으면 이후 시안 지출이 전부 '27 상하이에 조용히 쌓이는 경로였다.
- **날짜 칸 자정 넘김 보정** (`refreshStaleDates`, v3.6): iOS 홈 화면 앱은 백그라운드에서 며칠씩 살아 있어 밤을 넘겨 다시 열면 `ex-date`/`sp-date`가 어제로 남는다. 앱이 다시 보일 때(`visibilitychange`)와 기록·환전 탭 진입 시 갱신하되, **자동으로 채운 값(`_autoDay`)과 같을 때만** 바꾼다 — 사용자가 직접 고른 날짜는 건드리지 않는다.
- stat 숫자는 카운트업(animateValue)
- 하단 탭 3개: 홈 · 환전 · **기록**(평평한 탭, `data-tab="expense"`). 사용 빈도(지출 기록 하루 여러 번 > 환전 ≤1회/일 > 홈 개요)에 맞춘 구성. **관리는 하단에서 제외** — 우상단 헤더 톱니바퀴(`#header-manage`)→`showTab('manage')`로 진입(여행당 1회 사전 생성용이라 상시 노출 불필요). v3.2에서 강조 FAB(`.tab-btn-primary`) 원복: "디자인적으로 너무 튄다" 피드백.
- **헤더 버전 라벨은 제목 바로 오른쪽**(`#header-title-wrap` 내부, 제목→`#header-version`→앱스위처 chevron 순). balance_hj(`가계부 v9`)/snowball_hj(`우상향 v1`)와 동일 위치로 통일 — "동일 앱처럼" 느껴지게.
- **상태바는 `default`(불투명) — 세 앱 공통, `black-translucent`로 되돌리지 말 것** (2026-12-14): `black-translucent`면 웹 화면이 상태바 밑까지 깔리고, iOS가 상태바 아래로 '흐림+어둡게' 그라데이션을 **상태바보다 약 33pt 더 길게** 덮는다. 헤더 제목·톱니(화면 78~99pt)가 그 띠 안에 들어가 뿌옇게 번졌다. 실기기 캡처 실측: 헤더 배경(원래 균일한 14)이 위에서 아래로 5→14로 번지는 그라데이션, 제목 글자 경계 대비 145(우상향 222). 우상향만 처음부터 `default`라 또렷했다(balance는 v9에서 translucent로 바꿨었음).
  - iOS는 이 값을 **홈 화면에 추가하는 시점에 저장**한다(WebKit 버그 316008). 바꾼 뒤엔 아이콘을 지우고 Safari에서 다시 추가해야 반영된다 — 홈 화면 앱은 저장소가 따로라 재추가 후 PIN을 다시 입력한다.
  - 헤더 높이 `calc(54px + env(safe-area-inset-top))`는 그대로 둔다: `default`에선 inset 0 → 54px, 재추가 전(옛 설정 유지)엔 62 → 116px로 상태바를 피한다. 어느 쪽이든 깨지지 않음을 헤드리스 Chrome의 inset 에뮬레이션으로 확인했다(상세 헤더도 같은 식).
  - `viewport-fit=cover`는 유지 — 하단 탭이 `env(safe-area-inset-bottom)`(홈 인디케이터)을 쓴다.

---

## 트러블슈팅

| 증상 | 원인 | 조치 |
|---|---|---|
| 시트 백업이 안 쌓임 | GAS 배포본이 구버전이거나 authorizeOnce 미승인 | `clasp pull`로 배포본 확인, 편집기 실행 로그 확인 |
| 지출 저장이 막힘 | 해당 여행에 환전 기록 0건 | 정상 동작 — 환전 먼저 기록 |
| 내보내기 PIN 오류 | balance와 trip의 PIN은 동일해야 함 | Firebase Console에서 두 프로젝트 비밀번호 확인 |
| 배포가 반영 안 됨 | Actions 실패 또는 캐시 | GitHub Actions 로그 확인, 강력 새로고침 |
