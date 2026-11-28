# 지구인피자 관리앱 — 개편 인수인계 노트 (HANDOVER)

> 다음 세션이 이어서 작업할 수 있도록 진행 상황·결정사항을 기록합니다. 최신 내용이 위.

## 앱 기본
- 단일 파일 `index.html` (바닐라 JS). 데이터: localStorage `jgp_*` + 선택 Firestore 동기화(`SYNC_KEYS`).
- 로컬 실행: `.claude/launch.json` "지구인피자 — 프랜차이즈 관리 시스템" (npx serve, 포트 3001).
  - ⚠️ 미리보기에서 옛 버전이 보이면 서비스워커/캐시 해제 후 새로고침.
- 배포: `const APP_BUILD='YYYY-MM-DD-NN'` 올리고 → commit → `git push origin main` (GitHub Pages).
- 큰 수정 전 백업: `index.html.bak_YYYYMMDD_HHMMSS_*` (git 무시됨).

## 오너 결정사항 (2026-11-28)
- 배달앱: 배민·쿠팡이츠·요기요·땡겨요·먹깨비 모두 사용. 앱배달/가게배달 혼합.
- 고정비: **기본은 빼고 보기**, "고정비 포함" 켜면 항목별 세부 내역 포함 순이익. 나누는 방식 기본 = 매출 비중(개수 방식 선택 가능).
- 포장(부자재)은 채널마다 다름 → **부자재 세트**로 분리, 레시피 원본은 보존.
- 매장: 지금 1곳. 나중에 매장별/통합관리 연동 대비 → 설정을 `costModel`(매장 프로필) 한 덩어리로, 내보내기/가져오기 지원.
- 밀키트: 별도 레시피 유지(같은 재료 목록 공유).
- 부가세: 정확히(판매가÷11). 간이과세/제외 선택 가능.
- 오너 요청: 요청 외에도 전문가 관점에서 필요한 기능 제안·실행, 불필요한 부분은 정리하고 알려줄 것.

## 구조 (v2 원가 엔진, `/* 💡 원가 · 채널 엔진 v2 */` 블록)
- `costModel` (DB 'costModel', SYNC 포함): `channels[]`(type store/delivery/milkit), `fixed{items[{name,amount,scope}],method}`, `packKits[]`, `packRules{메뉴종류:{채널:kitId}}`, `targets{foodPct,netPct}`, `vatMode`, `storeProfile`.
- 재사용용 설정표: `CM_BIZ`(용어), `CM_CHANNEL_TEMPLATES`(채널 기본값), `CM_FIELDS`(채널 유형별 입력 항목 → 설정 화면 자동 생성).
- 핵심 계산: `cmProfit(recipe, chId, {includeFixed, price})` → lines/cost/net/rate. 밀키트: `cmProfitMilkit(p)`(내부적으로 `calcMkTotalCostPerItem`).
- 부자재 판정: `cmIsPackIng(ing)` — `ing.kind`('pack'|'food') 우선, 없으면 카테고리 '포장재'·이름(일회용/박스/봉투…) 추정.
- 부자재 결정 순서: 메뉴별 `recipe.packKits[ch]`('legacy'|'none'|kitId) → `packRules[메뉴종류][ch]` → 레시피 속 부자재.
- 메뉴 종류: `cmRecipeGroup` — 피자 등급(베이직…)은 '피자 L/M'으로 묶음.
- 배달비·쿠폰 같은 건당 비용은 `가격 ÷ 평균주문금액` 비율로 메뉴에 배분.
- 권장 판매가 `cmSuggestPrice`, 손익분기 `cmBep`.
- 마이그레이션 `cmInit()`(부팅 시 1회): 옛 `fees` 고정비 → fixed.items, 밀키트 고정비 → scope 'milkit', 레시피 속 부자재로 '○○ 기본 부자재' 세트 자동 생성. 구성이 다른 메뉴는 `packKits[ch]='legacy'`로 고정(원가 불변).
- 밀키트 계산(`calcMkOrderProfit`, 세트 계산)도 부가세 ÷11 · 지방소비세 제거 · 고정비는 `cmMkFixedPerOrder()`(고정비 포함 보기일 때만).

## 진행 상황
- [x] 1단계: 원가 엔진 + 판매 채널·원가 설정(채널/부자재 세트/고정비/부가세·목표 탭, 자동 저장) + 원가 분석(검색·초성·채널·정렬·주의 필터·채널 비교·가격 바꿔보기·권장가)
- [x] 2단계: 원부자재 빠른 가격수정(`openIngPrice`: 영향 메뉴·순이익 미리보기, `priceHistory`, 되돌리기), 재료/부자재 구분(`ing.kind`), 안 쓰는 재료·최근 가격 오름 필터, 레시피 모달 채널별 판매가(`recipe.channelPrices`)·순이익
- [x] 3단계: 통합 검색 `cmMatch`(전각→반각·초성·여러 단어) — 재료·레시피·원가분석·구입처·가맹점·매장조사·백라벨·입고기록·밀키트 고객·재료 자동완성
- [x] 4단계: 사이드바 재편(홈/원가 관리/판매·정산/매장 운영/가맹·확장/시스템), 하단탭 '원가', 대시보드(채널별 평균 순이익률·손 봐야 할 메뉴·손익분기·가격 오른 재료)
- [x] 5단계: 폰 폭(375px) 확인, 동기화 에코 무시(`hasPendingWrites`), APP_BUILD 2026-11-28-01 배포
- [x] 6단계 (2026-11-28-02): 매출 정산 ↔ 채널 설정 연결 — `stlPlatforms()`가 켜진 배달 채널을 따름(추가·이름·끄기 반영, 직접 추가한 앱은 `_stlGenericSettle` 범용 인식). '정산서 vs 채널 설정 점검' 표(`stlFeeCheckHtml`)와 [설정에 반영](`stlApplyActualRates`: 중개·결제율 + 월매출), 채널 카드에 최근 정산 실제율 표시(`cmActualHint`).

- [x] 7단계 (2026-11-28-03): 원가 분석 요약의 '적자 메뉴'·'목표 미달' 카드를 누르면 그 메뉴만 필터(`cmView.flt` 'loss'|'warn', 순이익률 낮은 순), 행마다 원인 태그·권장가(`cmWarnTags`). 옛 '주의 메뉴만' 체크박스 제거. 대시보드에 '목표 미달 전체 보기' 링크.

- [x] 8단계 (2026-11-28-04): **레시피(만드는 법) ↔ 판매 메뉴(채널별) 분리**. 오너: 매장/배달 구성·양이 다름(매장은 치즈 더·엣지 기본, 배달은 엣지 선택옵션), 세트 구성 완전히 다름, 밀키트는 10인치(매장·배달 M=11인치)로 레시피·토핑 순서 다름.
  - `salesMenus`(DB·SYNC): `{grp:'store'|'delivery', name,size,category,price,active, parts[{kind:'recipe',id,qty}|{kind:'ing',id,amount}], adjust{ingId:delta}, options[{name,price,parts}], packKit, appPrices{chId}}`. 배달 메뉴 1벌을 모든 배달앱이 공유, 앱별 가격만 다르게.
  - `smInit()` 첫 실행 시 레시피마다 매장·배달 메뉴 자동 생성(옛 channelPrices·packKits 이전, 배달 채널 priceAdd→0). 전환 전후 순이익 동일 검증.
  - 계산: `smVirtual(m)`→가상 레시피(`_menu`) → `cmProfit`. 부자재 `smResolvePack`(지정 없으면 구성 레시피별 채널 규칙 × 개수 → 세트는 박스 여러 개). 옵션 `smOptionProfit`.
  - 화면: 레시피 페이지 탭 [레시피|매장 메뉴|배달 메뉴|밀키트 메뉴], 메뉴 편집 `openMenuModal`(구성·양 조정·옵션·엣지 일괄·부자재·앱별 가격·순이익 미리보기·반대 채널로 복사). 원가분석/대시보드/손익분기/가격영향은 메뉴 기준. 채널 비교는 이름+사이즈로 매장↔배달 매칭(없으면 '판매 안 함').
  - 밀키트: 데이터는 그대로 `milkitProducts[].items`(주문·재고 영향 없음). [매장 레시피에서 가져오기] `mkCopyFromStore` = M 레시피 복사 + (10/11)² 면적비 축소(개수 단위 제외), 이후 밀키트 레시피 모달에서 순서·양 조정.

## 정리한 것 (오너에게 보고함)
- 홈의 "데이터 다시 가져오기" 버튼 제거 — 누르면 재료·레시피·구입처를 옛 자료로 통째로 덮어쓰던 위험 버튼(함수 `importRealData`는 첫 실행용으로만 남김).
- 옛 '수수료·세금 설정'(배달 3.5%·플랫폼 12% 일괄 적용, 부가세 10%·지방소비세 중복 차감) → 채널별 설정으로 대체. 옛 `fees` 데이터는 지우지 않고 보관.
- 밀키트 탭 안의 별도 비용 설정 → 통합 설정으로 이동(데이터 `milkitFees` 그대로).
- 저장 시 다른 필드를 지워버리던 재료/레시피 저장 로직 → 기존 필드 보존으로 수정.

## 다음에 할 일 (후보)
- 오너 입력 필요: 채널별 실제 수수료·배달비, 월 예상 매출(고정비 포함 보기용), 배달/매장 부자재 세트 구분(지금은 모든 채널이 '피자 L 기본 부자재' 같은 같은 세트 → 매장 홀은 박스 없는 세트로 바꾸는 등).
- `settlements`(매출 정산)은 Firestore 동기화 안 됨 — POS 엑셀 base64가 커서(1MB 한도) 분리 저장 설계 필요.
- '안 쓰는 재료' 61개 정리(오너 확인 후).
- 매장 여러 곳: `costModel`을 매장별로 두고 `storeProfile.id`로 구분 → 통합관리 앱이 각 매장 `costModel`+실적을 읽는 구조 권장. 지금은 내보내기/가져오기(JSON)로 매장 간 복사 가능.

## 다른 업종 재사용 가이드
- 용어: `CM_BIZ` / 채널 기본값: `CM_CHANNEL_TEMPLATES` / 입력 항목: `CM_FIELDS` (type별 배열: k,label,unit,hint,type=select,src='mk')
- 계산은 `cmProfit`(라인 아이템 배열 반환) 하나로 통일 → 화면은 lines만 그리면 됨.
- 목록 UI 패턴: `.cm-toolbar`(검색+select+토글) + `cmChips()`(분류 칩, 개수 표시) + `cmMatch()`(검색) + localStorage 보기상태(`cmView`,`ingView`).
