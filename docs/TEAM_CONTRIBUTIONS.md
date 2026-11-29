# 팀 기여 정리 — Fashion AI (FashionFit)

> 옷장 · 체형 · 날씨 · 취향을 분석해 코디를 추천하고, 부족한 옷은 쇼핑으로 이어 주는 Android 앱과 FastAPI 서버.
> 저장소: `JEC0387/capston-second` / 팀: **교수님의 최애들** / 지도교수: 안홍섭

작성일 2026-11-29 · 대상 `main` 브랜치 커밋 313건 전체 · 코드 대조 근거 `downloads/기여도_대조_근거.md`

---

## 1. 프로젝트 개요

| 구분 | 내용 |
|---|---|
| 앱 | Android · Kotlin · Jetpack Compose (`fashion_app/`, 패키지 `com.jeiu.fashionproject`) |
| 서버 | Python FastAPI (`backend/`) + Supabase(PostgreSQL) |
| 주요 기능 | AI 옷 등록(배경 제거 · 옷 종류 분류 · 대표 색), 옷장 · 착용 기록 · 통계, 코디 추천 엔진(색 · 날씨 · 상황 · 착용 기록 · 취향 · 체형), 5일 예보 · 상황별 코디, 저장한 코디 · 코디 일정, 체형 분석(촬영 가이드 · cm 측정 · 3D 아바타), AI 가상 피팅(자체 모델 서버 · Genlook · FASHN), 쇼핑 · 관심 상품 · 네이버 검색 연동, 개인 데이터 백업 · 복원 |
| 개발 기간 | 2026-06 ~ 2026-11 |

## 2. 팀 구성

| 이름 | 저장소 표기 | 주 담당 영역 | `main` 커밋 |
|---|---|---|---|
| 정의찬 (팀장) | `JEC0387`, `정의찬` | 서버 · DB · 계정/로그인 · 코디 저장/일정 · CI · 통합 병합 | 74건 |
| 이지민 | `jimnnieo-svg`, `unknown`, `이지민`, `Lee Ji-min`(`scsw02@fsst.cc`) | 초기 프로토타입 · 체형 분석 · 3D 아바타 · AI 가상 피팅 · 개인 데이터 인증 · 테스트/릴리스 | 227건 |
| 손유리 | `youlee8144` | 앱 화면 구조 · 쇼핑/상품 탐색 · 네이버 연동 · 데모 옷장 | 6건 |
| 황상윤 | `tkddbs`, `tkddbs8169` | 옷장 · 착용 기록 · 코디 추천 엔진 · 취향 학습 · 서버 배포 | 6건 |
| 합계 | | | 313건 |

커밋 수는 저장소에 남은 기록을 그대로 센 값이고, 순위나 비중을 뜻하지 않습니다. 한 커밋에 파일 200개가 실린 경우도 있어 건수와 작업량은 비례하지 않습니다.

## 3. 이 문서를 읽는 방법

- 근거는 `main` 브랜치 커밋 기록(작성자 · 메시지)과 커밋별 변경 파일 목록, 그리고 커밋에 실린 파일의 내용 해시(git blob) 대조입니다.
- `scsw02@fsst.cc`(`Lee Ji-min`)로 남은 커밋은 이지민의 학교 메일 작업분이라 같은 사람으로 묶었습니다.
- 작성자 이름이 `unknown`(143건)으로 찍힌 커밋은 모두 이지민 계정 이메일(`jimnnieo@gmail.com`)의 작업입니다. 다만 그중 2건(`5695b3a` 팀원 소스 검토용 재업로드 276개 파일, `745e10d` 10/25 전체 소스 백업 227개 파일)은 이미 팀에 있던 팀원 소스를 다시 실은 커밋이라 본인 창작으로 보지 않았습니다.
- 커밋 수는 저장소 기록을 그대로 센 값입니다. 한 커밋에 파일 200개가 실린 경우가 있어 건수와 작업량은 비례하지 않으며, 순위나 비중으로 읽지 않도록 숫자만 적었습니다.
- 커밋에 남지 않는 작업(회의 · 발표 · 코드 리뷰 · 멘토링)은 집계에 들어가지 않습니다.
- 파일 경로는 최종 `main` 기준이며, 이름이 바뀐 모듈은 최종 경로로 적었습니다.

---

## 4. 정의찬 — 팀장 · 서버/DB · 계정 · 통합

### 담당 영역

팀 저장소 운영과 병합을 맡았고, 서버 골격과 Supabase 데이터베이스 설계 · 연동 · 마이그레이션을 담당했습니다. 앱에서는 계정/로그인, 개인 데이터 저장 · 백업, 저장한 코디와 코디 일정, 옷값/착용당 비용, 선호 스타일, 알림, 서버 연결 상태 표시를 구현했습니다. GitHub Actions 빌드 · 테스트 파이프라인과 팀 브랜치 통합도 맡았습니다.

### 주요 구현 모듈

| 영역 | 모듈 (경로 생략: `fashion_app/app/src/main/java/com/jeiu/fashionproject/`, `backend/`) | 내용 |
|---|---|---|
| 서버 골격 | `main.py`, `schemas.py`, `weather.py` | FastAPI 앱 구성, 요청 · 응답 스키마, 날씨 조회 API |
| DB 설계 · 연동 | `database.py`, `db_api.py`, `db_models.py`, `apply_migrations.py`, `seed_catalog.py` | 옷장 · 착용 기록 · 선호 스타일 · 성별 · 관심 상품 · 취향 평가 · 체형 기록 테이블과 API, 상품 카탈로그 시드 |
| 마이그레이션 | `migrations/001_body_record_client_id.sql` ~ `004_outfit_book_and_prices.sql` | 체형 기록 식별자, 사용자 데이터 테이블, 백업 · 추천 기록, 코디 룩북 · 옷값 테이블 |
| 동기화 | `data/DbSync.kt`, `data/BackendApi.kt` | 폰 우선 저장 후 서버 반영, 서버가 꺼져 있으면 대기열에 두고 재연결 시 최신 상태로 정렬 |
| 계정 · 로그인 | `data/AuthStore.kt`, `ui/screens/LoginScreen.kt`, `auth_google.py`, `auth_social.py` | 게스트/계정 구분, Google · 카카오 · 페이스북 · Apple 로그인, 로그인 정보를 Bearer 계정에 연결 |
| 저장한 코디 · 일정 | `data/OutfitBook.kt`, `ui/screens/OutfitBookScreen.kt`, `ui/components/PlannedOutfitCard.kt` | 룩북 · 메모 · 착용 횟수, 날짜별 코디 예약, 일정대로 입었는지 확인 |
| 옷값 · 비용 | `recommend/CostPerWear.kt` | 옷값 합계 · 1회 착용 비용 · 가성비 순위 · 본전 미회수 옷 |
| 추천 · 쇼핑 확장 | `recommend/PreferredStyles.kt`, `ui/components/PreferredStyleChips.kt` | 선호 스타일 8종 선택과 추천 반영, 쇼핑 검색을 옷 관련으로 한정, 성별 필터, 코디 제목 · 이유 다양화 |
| 평가 · 통계 | `data/RecommendationLog.kt`, `ui/components/RecommendationStatsCard.kt` | 보여 준 추천 기록, 👍 · 실제 착용과 비교한 추천 성과, `/api/stats/overview` |
| 알림 | `notify/WeatherAlertWorker.kt`, `notify/WeatherAlertScheduler.kt` | 내일 날씨 푸시 알림(마이페이지 알림 설정 · 테스트 알림) |
| 서버 연결 | `data/ServerSettings.kt`, `ui/components/ServerAddressDialog.kt`, `ui/components/ServerStatusBadge.kt` | 서버 주소 저장 · 연결 확인, 연결 상태 표시 |
| 평가 도구 | `evaluation/eval_body.py`, `eval_classify.py`, `eval_recommend.py`, `import_size_charts.py` | 체형 측정 · 옷 분류 정확도 측정, 추천 성과 측정, 사이즈표 CSV → DB |
| CI · 빌드 | `.github/workflows/android-debug-apk.yml` | 단위 테스트 · APK 빌드 · Lint · 서버 테스트, Windows/Linux 설치 · 실행 검증 |
| 통합 | PR #2 ~ #27 병합 관리, `수정사항.md`, `docs/` 정리 | 팀 브랜치(`JUNG-EUICHAN`, `sangyoon`, `son-yuri`, `feature/*`) 병합과 총합본 관리, 팀원 작업을 `통합본 업로드` 커밋으로 main에 반영 |

### 주요 작업 내역

| 시기 | 작업 |
|---|---|
| 2026-09-22 | 팀 저장소 개설 — 첫 커밋은 `README.md` 1개 |
| 2026-09-25 | 앱 · 백엔드 소스 291개 업로드(`Add fashion app (Android) and backend source`), FastAPI 서버 골격 |
| 2026-10-05 | Supabase 변경 묶음(`capston_supabase_changes.zip`) 업로드 |
| 2026-10-12 ~ 10-13 | DB 연동 준비, 백업 시 기기 번호 · 체형 대기열 제외, 서버 정리. 10/13 16:24 `c79c169` "통합본 업로드"로 그날 오전까지의 팀 소스 80개 파일을 main에 반영(이 중 25개는 이지민이 같은 날 오전에 올린 파일과 내용 동일) |
| 2026-10-18 | DB 연동 완성 — 관심 상품 · 취향 평가 · 성별 · 사용자 데이터 저장, 옷 사진 백업 · 백업 코드 복원, 추천 기록 · 성과, 003 마이그레이션. 이어 저장한 코디 · 코디 일정 · 옷값/착용당 비용(004)과 전체 통계 API, 서버 주소 설정, 예전 DB 호환 |
| 2026-10-19 | Supabase 접속 드라이버 고정(psycopg2), Windows에서도 DB 상태 확인이 되도록 CI 보완 |
| 2026-11-02 | 선호 스타일 8종 + 마이페이지 변경 + 추천 반영, 쇼핑 검색을 옷 관련으로 한정, 옷장 사진 배경 통일, 가상 피팅 5단계, 성별 필터, Google · 카카오 · 페이스북 · Apple 로그인 |
| 2026-11-07 | 소셜 로그인을 Bearer 계정에 연결, ZIP 다운로드(.git 없음) 환경에서도 앱이 빌드되게 수정 |
| 2026-11-15 | 추천 상품 확대(8 → 19 → 50 → 100개), 상황 코디 8종, 코디 제목 · 이유 다양화, 👍👎 취소 · 바꾸기와 평가 반영, 코디 카드 높이 통일, 로그아웃 · 계정별 기록 분리와 재로그인 복원 |
| 2026-11-19 | AI 가상 피팅(서버 착장 생성) 플래그를 켜서 발표 시연 빌드 구성 |

---

## 5. 이지민 — 초기 프로토타입 · 체형 분석 · 3D 아바타 · AI 가상 피팅

### 담당 영역

프로젝트 초기에 화면 흐름과 서버 연동 규격을 먼저 만들어 팀 작업의 출발점을 잡았습니다. 이후 체형 분석 흐름 전체(촬영 가이드 → 실루엣 측정 → cm 환산 → 체형 분류 → 저장 · 동의)와 3D 아바타(파라메트릭 메시, cm 눈금 편집, GLES 렌더링), AI 가상 피팅(자체 모델 서버 · Genlook · FASHN 연동)을 담당했습니다. 여기에 개인 데이터 접근 인증 체계와 데이터 보존/복원 무결성, 앱 · 서버 테스트 스위트, APK 빌드 · 서명 · 릴리스 자동화, 팀 통합 PR을 맡았습니다.

### 주요 구현 모듈

| 영역 | 모듈 (경로 생략: `fashion_app/app/src/main/java/com/jeiu/fashionproject/`, `backend/`, `tools/`) | 내용 |
|---|---|---|
| 옷장 관심 옷 · 상품 카탈로그 | `data/ProductInterestStore.kt`, `data/ShopCatalog.kt`, `recommend/OutfitSources.kt` | 관심 옷 저장, 상품 카탈로그 · 성별 필터, 코디에 쓸 옷 범위(전체 / 관심 / 선택) 고르기 |
| 체형 기반 사이즈 추천 | `recommend/BodySizeRecommendation.kt`, `recommend/SizeRecommendationState.kt`, `recommend/BodyProfileAnalyzer.kt`, `recommend/BodyAwareOutfitScorer.kt`, `data/SizeCharts.kt` | 측정값으로 브랜드 사이즈 카드 제안, 사이즈표 비교, 체형을 반영한 코디 점수 보정 |
| 체형 데이터 동의 · 세션 | `data/BodyAnalysisCompletion.kt`, `data/BodyAnalysisSessionStore.kt`, `data/BodyRecords.kt` | 분석 완료 상태 · 세션 저장, 동의 전 추천 차단과 기록 삭제(정책 문서 `BODY_DATA_PRIVACY.md`) |
| 사이즈표 데모 서버 | `backend/demo_size_chart_server.py`, `backend/SIZE_CHART_DEMO.md`, `backend/tests/test_demo_size_charts.py` | 사이즈표 비교용 데모 API와 테스트 |
| 촬영 가이드 | `ui/camera/CaptureGuide.kt`, `ui/camera/PoseQualityRules.kt`, `ui/screens/CameraPreviewScreen.kt` | 정면 · 전신 촬영 자세 안내, 카메라 · 갤러리 공통 자세 기준, 가이드 위반 시 재촬영 안내 |
| 실루엣 · cm 환산 | `ui/viewmodel/SilhouetteMeasurer.kt`, `ui/viewmodel/BodyMeasurementCalculator.kt`, `data/CmRulerMath.kt` | 키 기준 픽셀 → cm 환산, 몸통 중심선 · 여러 줄 중앙값으로 폭 측정, 둘레 · BMI 추정과 출처 구분 |
| 체형 분류 · 안전장치 | `ui/viewmodel/BodyTypeClassifier.kt`, `ui/viewmodel/AnalysisSafety.kt`, `data/BodyAnalysisPersistence.kt` | 경계값 근처 · 측정 불확실 시 판정 보류, 45초 타임아웃, 잘못된 측정값 저장 · 추천 차단 |
| 체형 기록 · 동의 | `ui/screens/BodyHistoryScreen.kt`, `ui/viewmodel/BodyHistoryAnalyzer.kt`, `data/BodyMeasurementScope.kt`, `ui/components/PrivacyConsentDialog.kt` | 측정 기록 · 변화 그래프, 사이즈 추천, 개인정보 동의 · 기록 삭제 |
| 체형 진입 정리 | `ui/screens/BodyMethodSelectionScreen.kt`, `ui/components/ManualBodyEntryCard.kt`, `data/ManualBodyMeasurements.kt` | 사진 분석 / 3D 아바타 경로 분리, 치수 직접 입력, 측정 출처 통일 |
| 3D 아바타 | `data/PremiumAvatarMesh.kt`, `data/MannequinTopology.kt`, `data/MannequinStage.kt`, `data/AvatarProfile.kt`, `data/AvatarCentimeters.kt` | 치수 기반 연속 표면 마네킹 메시 생성 · 변형, 정점 · 노멀 보정, 프로필 저장 |
| 3D 편집 UI | `ui/components/PremiumAvatarEditor.kt`, `ui/components/CmRuler.kt`, `ui/components/AvatarSetupCard.kt`, `ui/components/BodyAvatarDialog.kt` | cm 눈금 드래그 · 0.5cm 숫자 입력, 부위별 치수 편집, 의상 오버레이 · 3D 코디 PNG 내보내기 |
| AI 가상 피팅(자체 모델) | `ui/screens/VirtualFittingScreen.kt`, `ui/screens/LocalVtonScreen.kt`, `data/LocalVtonRepository.kt`, `data/OnDeviceVtonEngine.kt` | 수동 배치(마법봉) 편집기, 로컬 모델 추론 실행기와 실패 단계 구분 |
| AI 가상 피팅(서버) | `data/ServerOutfitVtonRepository.kt`, `ui/screens/ServerOutfitVtonScreen.kt`, `backend/outfit_vton_api.py`, `genlook_outfit_provider.py`, `genlook_request_contract.py`, `local_vton_server.py`, `local_vton_worker.py`, `local_vton_parser.py`, `tryon_proxy.py` | 서버 착장 생성 요청 · 진행률 · 취소 · 결과 저장, 요청 동결과 결과 바인딩, 인증 프록시로 클라이언트 키 제거 |
| 개인 데이터 인증 | `data/DataAuth.kt`, `data/ServerConnection.kt`, `backend/auth_api.py`, `auth_admin.py`, `auth_limits.py`, `auth_provider_gate.py` | 접속 토큰 발급 · 회수 · 시도 제한, 사용자별 데이터 접근 분리, 연결 상태 · 재연결 판정, 제공자 경로 안전 게이트 |
| DB 마이그레이션 | `backend/migrations/006_auth_credentials.sql`, `007_auth_hardening.sql`, `legacy_personal/`, `migration_plan.py`, `migration_runner.py` | Bearer 자격 · 승인/제한 테이블, 적용 이력 검증(체크섬 · 계보)과 dry-run 실행기 |
| 테스트 | `fashion_app/app/src/test/`, `backend/tests/` | 화면 · 데이터 단위 테스트와 서버 테스트(인증 · VTON · 이미지 규격 · 마이그레이션 가드 등) |
| 빌드 · 릴리스 | `tools/apk_release.py`, `.github/workflows/android-debug-apk.yml` | 배포 버전 할당, APK 메타데이터 · 패키지 기능 검증, Preview 분리 서명, 아티팩트 보존과 Releases 게시 |
| 통합 | PR #19(QA 18611 통합 · 데이터 보호 · 이미지 규격 1,024 → 2,048), PR #23(Genlook 배포 라우트 복구 · 계정 전환 보호) | 팀 main에 개인 작업 이력 병합 |

### 주요 작업 내역

| 시기 | 작업 |
|---|---|
| 2026-06-09 | 초기 화면 구조·연동 규격 프로토타입을 별도 저장소([jimnnieo-svg/fashion-fit-android](https://github.com/jimnnieo-svg/fashion-fit-android))에서 먼저 구성 |
| 2026-10-05 | 인체분석 촬영 가이드와 키 기준 cm 측정 기능 구현(체형 분석 파이프라인 시작) |
| 2026-10-13 | 옷장 관심 옷 · 상품 카탈로그 · 코디 옷 범위 선택, 체형 기반 사이즈 추천 · 사이즈표 데모 서버, 체형 데이터 동의 · 세션 저장, 체형 인지 코디 점수를 자기 저장소에 커밋(08:04~10:36). 같은 날 16:24 팀 `main` `c79c169` 통합본 업로드에 이 파일 18개가 같은 내용으로 들어감 |
| 2026-10-18 | 실기기 · 체형 분석 안정화 — 분류기 분리, 실루엣 측정 개선, 불확실 판정 보류, 잘못된 값 저장 차단, 수동 배치와 AI 입어보기 분리, 화면 테스트 추가, 발표 품질 점검 |
| 2026-10-19 | AI 피팅을 보안 프록시로 연결하고 앱에 있던 클라이언트 키 제거 |
| 2026-10-25 | 인증 기반 개인 데이터 접근(P0) · 연결 복구(P1) · 백업 무결성, 3D 파라메트릭 아바타 뷰어, 측정 출처 통일과 사이즈표 비교, Preview/배포 APK 출처 분리 |
| 2026-11-02 ~ 11-05 | 사진/3D 방식 선택과 3D 편집 화면 정리, cm 눈금 드래그 · 0.5cm 입력, 메시 변형 · 노멀 보정, 자체 VTON 모델 서버(워커 · 파서 · 실행 가드), 실패 단계 구분, 실기기 QA |
| 2026-11-06 ~ 11-07 | Genlook 서버 착장 생성 어댑터 · 3상품 조합 · 진행률 · 검수 · 보존, Android 연동과 계정 전환 보호, 통합 PR #19(QA 18611 · 데이터 보호 · 이미지 규격 2,048) |
| 2026-11-09 ~ 11-15 | FashionFit 브랜딩 · 설치 테스트 앱, 3D 코디 PNG 내보내기, AI 피팅 실패 단계 · 결과 표시 정리, 3D 측정 저장 · 분석 흐름 통합, 옷장 · 홈 릴리스 UI 정리, PR #23 병합과 Pre-release APK 게시 |

---

## 6. 손유리 — 앱 화면 · 쇼핑/외부 연동 · 데모 옷장

### 담당 영역

팀 저장소 앱 코드의 시작점을 만든 쪽입니다. 2026-06-11 첫 커밋(`Add fashion app`, 117개 파일)으로 Compose 앱 화면 10개와 내비게이션 · 테마가 팀 저장소에 올라왔고, 온보딩 · 홈 · 옷장 · 체형 분석 · 스타일 분석 · 스타일 제안 · 쇼핑 · 상품 상세 · 날씨 코디 · 마이페이지 화면이 여기서 시작됐습니다. 이후 네이버 API 연동(이미지 검색 · 쇼핑인사이트), 성별 설정, 무신사 랭킹 데모 옷장, FASHN 입어보기 초기 연동을 맡았고, 프론트엔드 작업을 10/13 통합본 위에 병합했습니다.

### 주요 구현 모듈

| 영역 | 모듈 (경로 생략: `fashion_app/app/src/main/java/com/jeiu/fashionproject/`) | 내용 |
|---|---|---|
| 화면 구조 | `ui/screens/OnboardingScreen.kt`, `HomeScreen.kt`, `WardrobeScreen.kt`, `BodyAnalysisScreen.kt`, `StyleAnalysisScreen.kt`, `StyleSuggestionScreen.kt`, `ShopScreen.kt`, `ProductDetailScreen.kt`, `WeatherOutfitScreen.kt`, `MyPageScreen.kt`, `navigation/AppNavigation.kt`, `navigation/Screen.kt`, `ui/theme/` | 앱 화면 목록 · 이동 흐름 · 테마 · 카드형 레이아웃 |
| 쇼핑 탐색 | `ui/screens/ShopScreen.kt`, `ui/components/ShopSearchSheet.kt`, `ui/screens/ProductDetailScreen.kt`, `ui/viewmodel/ShopViewModel.kt`, `data/OutfitData.kt` | 추천 상품 / 스타일 검색 2가지 보기, 검색 필터, 상품 상세 · 찜하기 |
| 네이버 연동 | `data/NaverApiHubClient.kt`, `data/NaverImageSearchApi.kt`, `data/NaverImageSearchRepository.kt`, `data/ShoppingInsightApi.kt`, `data/ShoppingInsightRepository.kt` | 네이버 이미지 검색 · 쇼핑인사이트 클라이언트와 리포지토리, 홈 "요즘 날씨 인기 스타일" |
| 성별 설정 | `data/Gender.kt`, `ui/viewmodel/UserPreferencesViewModel.kt` | 마이페이지 성별 선택을 홈 · 쇼핑 · 날씨 코디 추천에 반영 |
| 데모 옷장 | `ui/screens/MusinsaClosetScreen.kt` | 무신사 랭킹 상품으로 만든 성별 맞춤 데모 옷장 + 날씨 코디 + 가상 피팅 진입 |
| 가상 피팅 초기 연동 | `data/TryOnRepository.kt`, `ui/components/OutfitPhoto.kt` | FASHN 기반 입어보기 요청 · 결과 표시, 옷 사진 위 표시 컴포넌트 |
| 날씨 코디 화면 | `ui/screens/WeatherOutfitScreen.kt`, `ui/viewmodel/WeatherViewModel.kt`, `data/WeatherRepository.kt` | 기온별 코디 화면, 한 번 받은 날씨 재사용 · 강제 새로고침 |
| 프론트 통합 | `docs/MERGE_SON_YURI.md` | 10/06 · 10/13 작업을 10/13 통합본 위에 병합하고, 팀 버전과 충돌하는 부분(옷장 · 카메라 · 체형 분석)의 유지 기준 정리 |

### 주요 작업 내역

| 시기 | 작업 |
|---|---|
| 2026-06-11 | 팀 저장소 앱 최초 커밋 — Compose 앱 화면 10개와 내비게이션 · 테마 · 앱 아이콘 · 기획서와 데모 스크린샷(파일 117개) |
| 2026-06-12 | 화면 기능 보강 — 버튼 · 검색 필터 · 코디 데이터 · 이미지 갱신, 카메라 미리보기, 체형 분석 · 날씨 뷰모델, Unsplash 사진 검색, 쇼핑 검색 시트 |
| 2026-10-06 | 네이버 API HUB 연동(이미지 검색 · 쇼핑인사이트), 성별 설정과 맞춤 추천, 쇼핑 탭 추천/검색 2가지 보기, 홈 인기 스타일 |
| 2026-10-17 | 무신사 랭킹 데모 옷장, 가상 피팅(입어보기), 네이버 사진 검색 추가 후 10/13 통합본에 병합 |

---

## 7. 황상윤 — 옷장 · 착용 기록 · 코디 추천 엔진 · 서버 배포

### 담당 영역

앱의 데이터 모델과 추천 로직을 세운 쪽입니다. 옷장 저장소와 옷 등록 파이프라인(배경 제거 → 옷 종류 분류 → 오려내기 → 대표 색), 착용 기록 · 달력 · 통계, 안 입는 옷 알림, 규칙 · 점수 기반 코디 추천 엔진, 취향 학습, "이것만 사면 코디 완성", 상황별 규칙을 구현했습니다. 서버에서는 옷 분류 모델(fashion_detection), 외부 API 프록시, Railway 배포 구성을 맡았습니다.

### 주요 구현 모듈

| 영역 | 모듈 (경로 생략: `fashion_app/app/src/main/java/com/jeiu/fashionproject/`, `backend/`) | 내용 |
|---|---|---|
| 옷장 데이터 | `data/WardrobeStore.kt`, `data/ClothingCategories.kt`, `data/SampleWardrobe.kt`, `data/SampleWearHistory.kt` | 흩어진 옷 목록을 저장소 하나로 통일, 옷 고유 번호 · 등록일 · 종류 · 계절, 샘플 옷 12벌과 지난 착용 기록 |
| 옷 등록 | `ui/viewmodel/BackgroundRemover.kt`, `ui/viewmodel/WearAnalyzer.kt`, `ui/screens/AddClothingScreen.kt`, `ui/viewmodel/AddClothingViewModel.kt` | ML Kit 배경 제거, 옷만 오려내기, 대표 색 추출, 사진 3종 앱 폴더 보관 |
| 착용 기록 | `data/WearLogStore.kt`, `ui/screens/WearLogScreen.kt`, `ui/screens/WearCalendarScreen.kt` | 오늘 입은 옷 기록 · 수정, 달력, 이번 달 기록 일수 · 최다 착용 TOP 5 |
| 안 입는 옷 | `ui/components/UnwornAlertCard.kt` | 3개월 미착용 옷 알림, 계절 제외, 정리/계속 보관 |
| 추천 엔진 | `recommend/OutfitEngine.kt`, `recommend/ColorHarmony.kt`, `recommend/WeatherRules.kt`, `recommend/SituationRules.kt`, `recommend/StyleTagger.kt`, `recommend/ForecastAlerts.kt` | 날씨 · 계절 · 상황 필터 → 조합 생성 → 점수(색 · 날씨 · 상황 · 착용 기록 · 스타일 · 취향) → 중복 없이 고르기 → 추천 이유 |
| 추천 화면 | `ui/screens/OutfitRecommendScreen.kt`, `ui/components/OutfitCard.kt`, `ui/components/ForecastStrip.kt`, `ui/components/NotEnoughClothesCard.kt` | 오늘 / 5일 예보 / 상황별 탭, 5일 날씨 띠, 코디 카드, 옷 부족 안내 |
| 취향 학습 | `data/TastePreferenceStore.kt`, `ui/components/TasteReportCard.kt`, `ui/screens/StylePreferenceScreen.kt` | 👍👎 · 착용 기록으로 스타일 · 색 · 종류 · 조합 방식 학습, 내 취향 리포트 |
| 부족 아이템 | `data/BasicItems.kt`, `recommend/MissingItemFinder.kt`, `ui/screens/MissingItemScreen.kt` | 기본템 31개 + 쇼핑 상품 후보, "이것만 사면 코디 N개", 외톨이 옷, 상황별 부족 아이템 |
| 옷 분류 서버 | `backend/fashion_detection.py` | DeepFashion2(YOLOv8) 13종 분류 + COCO 가방류 보완, 모델 자동 다운로드 |
| 외부 API 프록시 | `backend/naver.py`, `backend/weather.py`, `backend/main.py`, `backend/tests/test_external_api_proxy.py` | 날씨 · 네이버 이미지 검색을 서버가 대신 호출하도록 옮겨 앱에서 키 제거 |
| 배포 | `backend/Dockerfile`, `backend/railway.json`, `backend/.dockerignore`, `ui/components/ServerAddressDialog.kt` | Railway 배포 구성, 앱 기본 서버 주소 전환, 서버 주소 입력 다이얼로그 |
| 문서 | `수정사항.md`, `fashion_app/plans/계획1~4`, `서버 업로드 진행 상황.md` | 기능별 수정 내역과 4단계 개발 계획, 배포 · DB 구조 정리 |

### 주요 작업 내역

| 시기 | 작업 |
|---|---|
| 2026-10-06 | 옷장 · AI 옷 등록 · 착용 기록 · 코디 추천 1차 구현, 샘플 옷 12벌, 옷 분류 서버, 4단계 계획 문서 |
| 2026-10-12 | 취향 학습과 "이것만 사면" 제안, 취향 리포트 카드, 기본템 목록, DB 연동 준비 |
| 2026-10-18 | Railway 서버 배포 파일 추가, 앱 기본 서버 주소를 Railway로 변경, 서버 · Supabase 구조 정리 문서 |
| 2026-10-19 | 날씨 · 네이버 이미지 검색을 서버가 대신 호출하도록 변경(키를 앱에서 서버로 이동), 프록시 테스트 추가 |

---

## 8. 코드로 확인된 전달 경로

같은 파일이 여러 레포에 나뉘어 있어, 파일 내용 해시(git blob)를 비교해 **누가 먼저 만들었는지** 확인했습니다. 해시가 같으면 바이트 단위로 같은 파일입니다. 자세한 대조 기록은 `downloads/기여도_대조_근거.md`에 있습니다.

| 시점 | 확인된 내용 |
|---|---|
| 2026-09-22 · 09-25 | 정의찬이 팀 저장소를 열고(README 1개), 09-25에 앱 · 백엔드 291개 파일을 한 번에 업로드 |
| 2026-10-05 | 이지민의 체형 분석 첫 커밋(촬영 가이드 · cm 측정, 13개 파일) |
| 2026-10-13 | 이지민이 08:04~10:36에 옷장 관심 옷 · 상품 카탈로그 · 코디 옷 범위, 체형 기반 사이즈 추천 · 사이즈표 데모 서버, 체형 데이터 동의 · 세션, 체형 인지 코디 점수를 자기 저장소에 커밋 → 같은 날 16:24 정의찬 `c79c169` "통합본 업로드"에 그중 18개 파일이 **동일 내용**으로 main에 들어감 |
| 2026-10-18 | 이지민의 SAFEPOINT 단위 작업(분류기 분리 · 실루엣 측정 개선 · 판정 보류 등)을 같은 날 통합 커밋으로 정리 |
| 2026-10-25 | ZIP(`capston-second-main (4).zip`) 기반 P0 인증 · P1 연결 복구 · 백업 무결성 작업 — `docs/PHASE1_REPORT.md`에 기준 ZIP과 SHA-256 기록 |

- 2026-10-20~24에는 팀 저장소(브랜치 · 태그 포함)와 이지민 저장소 모두 커밋이 없습니다. 팀 저장소 기준 전달이 기록으로 남은 날짜는 10/13과 10/25입니다.
- 이지민 PR #19 · #23은 본인 계정으로 열어 병합된 기록이 남아 있습니다.

---

## 9. 함께 만든 부분

한 사람이 시작하고 여러 사람이 이어서 손댄 영역입니다. 파일 단위로 보면 아래 모듈은 여러 사람의 커밋이 남아 있습니다.

| 영역 | 흐름 |
|---|---|
| 화면 이동 | `navigation/AppNavigation.kt`, `navigation/Screen.kt` — 정의찬 · 이지민 · 손유리가 모두 수정. 새 화면이 늘 때마다 함께 갱신 |
| 홈 · 마이페이지 | `HomeScreen.kt`, `MyPageScreen.kt` — 카드 구성 · 설정 항목이 기능 추가에 맞춰 계속 확장 |
| 옷장 | `WardrobeStore.kt`, `WardrobeScreen.kt` — 황상윤이 저장소 · 등록 흐름을 만들고, 이지민이 관심 옷 · 상품 카탈로그 · 코디 옷 범위 선택(10/13)을, 정의찬이 DB 동기화를 더함 |
| 체형 | 측정 · cm 환산 · 3D 아바타 · 화면은 이지민, 기록 저장 · 동의 상태의 DB 경로는 정의찬 |
| 가상 피팅 | 손유리의 FASHN 초기 연동 → 이지민의 인증 프록시 · 자체 모델 서버 · Genlook 구조로 확장 |
| 추천 | 황상윤의 규칙 · 점수 엔진 → 이지민의 체형 인지 점수 · 사이즈 추천(10/13) → 정의찬의 취향 · 상품 수 · 상황 확장 |
| 서버 · DB | 정의찬의 스키마 · 마이그레이션 001~005에 이지민의 인증 마이그레이션 006·007과 계보 검증을 더함 |
| 문서 | `README.md`, `수정사항.md`, `docs/` — 기능이 바뀔 때마다 담당자가 인계 · 검증 문서를 남김 |

## 10. 저장소 규모 (최종 `main` 기준)

| 구분 | 규모 |
|---|---|
| 커밋 | 313건 |
| 전체 파일 | 940개 |
| 앱 소스 (Kotlin) | `fashion_app/app/src/main/` 203개 파일 |
| 앱 테스트 | `src/test/` 153개 파일, `src/androidTest/` 4개 |
| 서버 (Python) | `backend/` 178개 파일 (테스트 71개 포함) |
| DB 마이그레이션 | `backend/migrations/` 7개 + `legacy_personal/` 7개 |
| 문서 | `docs/` 98개, 루트 `README.md` · `수정사항.md` |
| 자동 빌드 | GitHub Actions 워크플로 1개(테스트 · Lint · APK 빌드 · 서명 검증) |
| 배포 | GitHub Releases APK 11건 |

## 11. 참고

- 커밋 작성자 표기가 사람마다 여러 개로 남아 있어(`unknown`, `jimnnieo-svg`, `이지민`, `Lee Ji-min`) 이메일 기준으로 한 사람으로 묶었습니다.
- `backend/migrations/legacy_personal/`은 개인 작업 브랜치의 원본 SQL 바이트를 보존한 폴더로, 팀 계보와 별도로 관리합니다.
- 커밋 수는 작성자 이메일 기준으로 센 값입니다. 대량 업로드 · 병합 커밋이 있어 건수와 실제 작업량은 비례하지 않으며, 순위나 비중으로 읽지 않도록 숫자만 적었습니다.
- 파일 귀속은 커밋별 변경 파일 목록과 파일 내용 해시 대조로 확인했습니다. 전체 대조 기록은 `downloads/기여도_대조_근거.md`에 있습니다.
- ZIP으로 주고받은 작업(예: 10/25 `capston-second-main (4).zip`)은 ZIP 안 파일과 커밋 파일이 같아도 ZIP 자체가 저장소에 남지 않으면 누가 먼저 만들었는지까지는 드러나지 않습니다. 커밋 병합으로만 들어온 파일도 마찬가지입니다.
- 기능이나 담당이 바뀌면 해당 인원의 모듈 표와 작업 내역을 함께 갱신해 주세요.
