# 체크리스트 — Claude Code Project Timeline 대시보드

## Task 1 — 기존 SVG 네트워크 뷰에 팬/줌/드래그 (무빌드, index.html)
- [x] 모듈 스코프 `net` 상태 추가
- [x] renderNetwork에서 `net` 채우기 + 클릭 핸들러에 드래그 가드 추가
- [x] init 1회: 휠 줌 / 배경 팬 / 노드 드래그 / 더블클릭 리셋
- [x] window mousemove·mouseup 리스너 중복 등록 방지 (1회만)
- [x] 인라인 스크립트 `node --check` 문법 통과

## Task 2 — 네트워크 뷰만 React + React Flow 페이지로 분리 (network-flow/)
- [x] Vite + React + reactflow 스캐폴딩 (package.json, vite.config.js, index.html, main.jsx)
- [x] projects.js — index.html 데이터 추출 (62개 확인)
- [x] layout.js — 기존 force-directed 레이아웃 이식 (초기 좌표)
- [x] App.jsx — 노드(카테고리 색)·엣지(태그≥2)·MiniMap·Controls·카테고리 필터·정보 패널
- [x] .gitignore (node_modules, dist) + README
- [x] `npm install` → `npm run build` 성공 (199 modules, dist 생성)
- [x] dev 서버 런타임 확인 — 노드 62·핸들 124·엣지 51(상태) 렌더, JS 에러 없음

## Task 3 — 프로젝트 데이터 JSON 단일화 (2026-06-20)
- [x] index.html 인라인 배열을 추출해 `projects.json` 단일 원본 생성 (62개)
- [x] `scripts/build-data.js` — projects.json → index.html 인라인 + network-flow/src/projects.js 재생성
- [x] 빌드 실행 → 양쪽 재생성, `node --check` 통과, 인라인 배열 62개 검증
- [x] `npm run build` 성공(199 모듈) + dev 프리뷰 노드 62·핸들 124·콘솔 에러 0 확인
- 데이터 수정 시: **projects.json만 고치고 `node scripts/build-data.js` 실행**

## Task 4 — 옵시디언 스타일 + 테마 + 배포 (2026-06-20~)
- [x] 네트워크 뷰 옵시디언 그래프뷰 스타일 (원형 노드·연결수 비례 크기·연한 엣지)
- [x] 다크 모드 토글 (Carbon Gray 100 토큰, OS 설정 따름, localStorage 저장)
- [x] 맨 위로 버튼, README, GitHub Pages 배포 → https://takeused.github.io/dashboard1/

## Task 5 — 성능·접근성·인터랙션 (2026-06-20)
- [x] 네트워크 레이아웃 캐시(computeNetLayout) — 필터 시 재시뮬 없음, 좌표 안정
- [x] 검색 150ms 디바운스, 노드 키보드 접근(tabindex·Enter), prefers-reduced-motion
- [x] 태그 클릭 → 검색 (카드·정보 패널 공통 위임)

## Task 6 — 차트·라이브 시뮬·스토리 재생 (2026-06-20)
- [x] SVG 차트 5종: 월별 스택막대·누적 성장곡선·카테고리 분포(클릭→필터)·태그 Top12(클릭→검색)·카테고리 물결(스트림그래프)
- [x] 히트맵 다크모드(color-mix) + 셀 클릭 → 날짜 점프(jumpToDate)
- [x] 라이브 force 시뮬(rAF, 알파 감쇠) — 드래그 시 스프링 3배·모멘텀 주입으로 출렁임
- [x] 노드 호버 이웃 하이라이트, 통계 카운트업(setStat), 차트 진입 리빌(IO+안전망)
- [x] 스토리 재생(startReplay): 날짜 커서 흐르며 노드 팝 등장·히트맵 점등·차트 성장, 조작 시 자동 중단
- [x] 기록 인사이트 6종(renderInsights), 공유 카드 PNG(downloadShareCard, 1200×630)
- [x] OG 메타태그·파비콘, pill 버튼 다크 오버라이드

## Task 7 — 데이터 (2026-06-28)
- [x] D:\01 WORK 폴더 재조사 — 폴더 내용 직접 확인 후 6개 추가 (70→76개)
- [x] 누적 차트 최대값 라벨 잘림 수정 (상단 패딩 T 14→28)

## Task 8 — 시각화·타임라인·기능 대확장 (2026-07-04)
- [x] projects.json에 `series` 필드 추가 (Slide-maker·KISTI MCP·ScienceON/NTIS·Nemotron 설문·Dashboard, 5개 시리즈)
- [x] 타임라인: 월 스티키 헤더, 카테고리색 레일 도트(`.tl-row`), 정렬 토글(최신/오래된순, URL 동기화)
- [x] NEW 뱃지(실제 날짜 기준 최근 7일), 시리즈 뱃지 + 시리즈 전용 필터(칩으로 해제)
- [x] 월별 활동 차트 막대 클릭 → 해당 월만 필터(칩으로 해제), URL 동기화
- [x] 기술 지도 뷰 추가 (`renderTagMap`) — 태그 공출현 force 레이아웃, 등장≥2 태그만 노드(45개),
      공출현≥2만 엣지(36개), 기존 `.tag-filter` 클릭 위임 재사용, 노드 색=최다 등장 카테고리
- [x] 요일별 활동 차트 (월~일 스택 막대, 주말 라벨 강조)
- [x] `scripts/scan-folders.js` — 작업 폴더 YYMMDD 접두어 파싱 → projects.json 날짜 대조,
      미등록/빈 폴더 리포트
- [x] 프로젝트 딥링크(`?p=이름`, 로드 시 jumpToProject 재사용) + 카드·네트워크 정보패널 링크 복사 버튼
- [x] Markdown 작업 보고서 내보내기(그룹→카테고리 순, 유틸리티 스트립 버튼 + 커맨드 팔레트)
- [x] network-flow 아카이브 결정 — build-data.js가 더 이상 `network-flow/src/projects.js` 갱신 안 함,
      양쪽 README에 아카이브 안내 추가 (신규 기능은 index.html에서만)

## Task 9 — 모멘텀 게이지 (2026-07-04)
- [x] `renderMomentumGauge` — 최근 4주 이동평균 생산 속도 vs 전체 기간 평균 비율을 3구간
      반원 계기판(휴지기/평온/가속 중)으로 시각화, 바늘로 표시
- [x] 기준 시점은 실제 오늘이 아니라 필터된 항목의 최신 날짜(asOf) — 큐레이션 공백으로
      항상 "휴지기"로 오판되는 것을 방지
- [x] 빈 배열·2건 미만·동일 날짜(0주) 등 경계 케이스 가드 (Node로 별도 시뮬레이션 검증)
- [x] charts-grid에 6번째 카드로 추가, renderCharts() 디스패치에 연결

## Task 10 — 데이터 갱신 (2026-09-06)
- [x] scan-folders.js 리포트 대조 — 마지막 등록(2026-07-19) 이후 미등록 폴더 4건 확인
- [x] Scroll World 시네마틱·중장기 종합계획 정책동향·키움 REST API 트레이딩·NEPSA 워크벤치 추가 (78 → 82)
- [x] build-data.js 재생성 + 인라인 배열 82건 json 일치 검증, http 서빙으로 82행 렌더·콘솔 에러 0 확인
- 4건 모두 배포 URL 미확인 → url 필드 비움. 배포처 확인되면 채울 것
- projects.json은 **날짜순 정렬이 아니라 추가순**이다. 정렬하면 diff가 전체로 번지니 끝에 append할 것

## Task 11 — 데이터 갱신 (2026-10-03)
- [x] scan-folders.js 대조 — 2026-09-18 이후 미등록 폴더 5건 확인 (현재 86 → 90)
- [x] 울진 산불 위성영상 분석·Claude Code 모드·JEV 재난유형 분류 테스트·카톡 썸 지수 측정기 추가
- [x] build-data.js 재생성, 인라인 스크립트 문법 검사, http 서빙으로 90행 렌더·콘솔 에러 0 확인
- 울진 위성영상은 저장소가 비공개라 url 비움. 썸 지수 측정기는 https://some-meter.vercel.app/ 확인 후 반영
- `261003 유튜브 맛집 네이버 지도 저장`은 md 파일 1개뿐이라 제외 (큐레이션 기준: 자료만 있는 폴더)

## Task 12 — 데이터 건강 점검·태그 정리 (2026-10-10)
- [x] `scripts/check-data.js` — 필수 필드·cat/status/group 값·이름/태그 중복(오류), 태그 별칭·설명 150자 초과(경고), url 없는 wip 업무 항목·1회 태그 비율(참고) 리포트. 오류 있으면 종료 코드 1
- [x] 태그 별칭 8쌍 병합(웹 스크래핑→Web Scraping, 멀티 에이전트→멀티에이전트, Fine-tuning→파인튜닝, 시각화→데이터 시각화, 한국 공공데이터→공공데이터, R&D 기획→R&D, HWPX→HWP, 스킬 관리→Skills). 189 → 181개
- [x] build-data.js 재생성, http 서빙으로 기술 지도 60노드·콘솔 에러 0 확인
- 새 항목 추가 후 `node scripts/check-data.js` 실행. 별칭 경고가 뜨면 표준 태그로 바꿀 것(별칭 목록은 스크립트 상단 `TAG_ALIASES`)
- 1회 태그 132→121개(67%)는 그대로 둠 — 의미가 확실히 같은 쌍만 병합했고, 나머지는 정당한 고유 태그라 억지 병합 안 함

## Task 13 — 진행 중 보드 (2026-10-10)
- [x] 뷰 토글에 "진행 중 보드"(`?view=wip`) 추가 — `renderWipBoard`: status가 wip인 항목만, 등록일 기준 경과일로 3구간(2개월 이상 / 2주~2개월 / 최근 2주)을 오래된 것부터 표시
- [x] 카드는 `buildTlRow` 재사용(즐겨찾기·태그·결과 열기·링크 복사 그대로), 카드마다 "N일 경과" 뱃지(2개월 이상은 강조색), 상단에 요약 한 줄
- [x] 그룹·카테고리·검색·즐겨찾기 필터가 보드에도 적용됨, 커맨드 팔레트에 "진행 중 보드 보기" 추가
- [x] http 서빙으로 14건·7/5/2 구간·오래된 순·뷰 전환·카테고리 필터(3건) 확인, 콘솔 에러 0
- 경과일은 **실제 오늘** 기준(모멘텀 게이지의 asOf와 다름). 프로젝트 `date`는 등록일 한 개뿐이라 "마지막 갱신일"이 아니라 "등록일 기준 경과일"임

## Task 11 — 데이터 갱신·비공개 제외 (2026-10-23)
- [x] 다른 세션이 82 → 94로 늘린 내역을 반영, 비공개로 정한 프로젝트 1건을 projects.json에서 제거 (94 → 93)
- [x] scan-folders.js가 gitignore된 `.scan-exclude.local`(한 줄당 폴더명)을 읽어 제외 — 비공개 폴더명이 공개 저장소에 남지 않게 분리
- [x] 10월 신규 폴더 3건 추가 (EmbeddingGemma 2·REA 실습·ASTRA 사이트, 93 → 96), 인라인 배열 96건 확인
- [x] 2026-10-30: 신규 폴더 1건 추가(Scientific Agent Skills 연구 기획 실습, 96 → 97)
- 비공개 프로젝트는 **projects.json·문서 어디에도 이름을 적지 말 것**. 제외는 `.scan-exclude.local`에만 기록 (git 이력에 이미 올라간 항목은 별도 정리 필요)
- 파일 1개짜리 개인 자료 폴더(엑셀 로드맵, 맛집 목록 md)는 큐레이션 대상에서 제외

## Task 14 — 데이터 갱신 (2026-12-30)
- [x] scan-folders.js 대조 — 미등록 후보 9건의 내용을 확인하고 2건 추가 (97 → 99)
- [x] build-data.js 재생성, check-data.js 오류·경고 0, http 서빙으로 렌더 확인
- 외부 저장소 클론 1건과 중복 클론 1건은 `.scan-exclude.local`에 추가
- 2건 모두 배포 URL이 없어 url 비움. 비공개 저장소 프로젝트 5건은 올렸다가 사용자 결정으로 같은 날 내리고 `.scan-exclude.local`에 기록

## Task 15 — 네트워크 뷰를 Canvas 그래프 엔진으로 교체 (2026-12-30)
- [x] SVG 네트워크 뷰를 Canvas 엔진(`NG`, `ng*` 함수)으로 교체 — 클릭 물결·이웃 궤도 정렬·카메라 이동·빛 입자·상시 부유
- [x] 필터 결과만으로 재배치하고 화면에 자동 맞춤, 겹치는 이름은 연결 수 순으로 숨김
- [x] 조절판(반발력·연결 거리·중심 인력·점 크기·카테고리별 모으기·연결 없는 점 숨기기, localStorage `netOpt`), 전체 화면
- [x] 정보창 이웃 목록 이동, 방향키 탐색, 터치 드래그·두 손가락 확대, 모션 최소화 대응, 스토리 재생 연동
- [x] 드래그 커서 오차 0, 필터 39노드 재배치, 다크·모바일, 프레임당 1ms 미만, 콘솔 에러 0 확인

## Task 16 — 기술 지도에도 같은 그래프 엔진 적용 (2026-12-30)
- [x] 엔진을 `createGraph(cfg)`로 묶어 `networkGraph`·`tagGraph`가 함께 사용, 옛 SVG 기술 지도 코드 제거
- [x] 태그 클릭 = 선택(물결·이웃 정렬), 검색은 정보창의 "이 태그로 검색" 버튼으로 이동
- [x] 정보창에 함께 쓰인 기술·사용한 프로젝트 목록 (프로젝트를 누르면 타임라인으로 이동)
- [x] 스토리 재생에서 기술이 쌓이는 과정 표시, 조절판 설정은 localStorage `tagOpt`에 따로 저장
- [x] 두 화면 모두 드래그·필터·재생·조절판·다크 모드 확인, 콘솔 에러 0

## Task 17 — 진행 중 보드 재설계 (2026-12-30)
- [x] 경과일 구간 목록 → 4칸 보드(집중·진행·마무리·점검), 요약 수치 4개, 경과 지도(시작일 축)
- [x] 카드 끌어 옮기기(마우스·펜), 옮긴 배치는 localStorage `boardLanes`에 저장, 자동 분류로 되돌리기
- [x] 상세 창(`<dialog>`) — 칸 옮기기·전체 설명·버전 이력·태그가 겹치는 완료 프로젝트·네트워크/타임라인 이동
- [x] 끌기·Esc 취소·검색·정렬·즐겨찾기·다크·900px·모바일 확인, 콘솔 에러 0

## Task 18 — 타임라인 재설계 (2026-12-30)
- [x] 월 탐색기(건수·카테고리 구성 막대, 빈 달 표시) — 스크롤을 따라가고 누르면 이동, 1000px 이하에서는 위쪽 가로 띠
- [x] 시간 축 채움·현재 날짜 강조, 14일 이상 빈 구간 표시, 카드 등장 효과(모션 최소화 대응)
- [x] 카드 클릭 = 상세 창(진행 중 보드와 공용), 이전/다음 버튼·방향키로 넘기기. 결과 링크는 "결과 열기" 버튼으로만
- [x] 검색어 강조, 완료·진행중 뱃지를 다크 모드 색으로 교체
- [x] 월 이동 13개월 × 밀도 2종, 검색·정렬·재생·히트맵 이동·보드·다크·375px 확인, 콘솔 에러 0

## 다음 후보 (미착수)
- [x] 태그 공출현 지도 팬/줌 추가 (2026-10-03) — 휠 줌(커서 고정)·배경 드래그 팬·더블클릭 리셋, 노드 클릭(검색)은 유지, 필터 재렌더에도 viewBox 보존(`tagVB`)
- [x] 시리즈 계보 시각화 (2026-10-29 재개·완료) — 병합 유지 + 최신본 5건에 `lineage`(이전 버전의 label·date·note) 복원(34f3e90^ 기록 기준), 카드에 `v1 → v2 → 현재` 칩 스트립 표시(`lineageHTML`). 현재 라벨은 이름 끝 `vN`에서 추출. 휴면 중이던 시리즈 뱃지·필터·SERIES_MAP 코드는 같은 날 삭제(`?series=` URL 파라미터도 무시됨)

## 알려진 사항
- Task 2를 헤드리스 프리뷰로 열면 React Flow가 컨테이너 크기를 0으로 측정(에러 #004)해
  엣지 path와 fitView가 적용되지 않는다. ResizeObserver 미발화로 인한 프리뷰 환경 한계이며,
  일반 브라우저(`npm run dev`)에서는 정상 렌더된다.
- Claude Code 헤드리스 프리뷰에서는 rAF·IntersectionObserver·CSS 트랜지션·setTimeout이
  스로틀/동결된다. 시뮬·카운트업·IO 검증은 폴리필 주입 또는 수동 tick 구동으로 해야 하며,
  getComputedStyle의 트랜지션 중간값을 최종값으로 오판하지 말 것.
- 이 저장소는 여러 세션(기기)에서 동시 작업된다. push 전 `git fetch` + `git log HEAD..origin/main`
  확인 후 필요 시 `git pull --rebase`.
