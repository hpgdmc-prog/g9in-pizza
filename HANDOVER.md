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
- [ ] 2단계: 원부자재 빠른 수정(가격 인라인 수정·영향 미리보기·가격 이력·부자재 구분), 레시피 모달에 채널가격/원가 미리보기
- [ ] 3단계: 긴 목록 검색·필터(구입처·레시피·백라벨·입고기록·가맹점·고객…)
- [ ] 4단계: 메뉴 구조 단순화(사이드바 그룹 재편), 대시보드(손익분기·가격 오른 재료·채널 손익)
- [ ] 5단계: 폰 화면 검증, 배포, 정리 목록 보고
