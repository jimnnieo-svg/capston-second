# 기여도 대조 근거 — jimnnieo-svg 레포 vs JEC0387/capston-second

> `downloads/팀_기여_정리_초안.md`를 고칠 때 쓴 실제 코드 대조 기록입니다.
> GitHub에는 아무것도 올리지 않았고, 전부 로컬 클론에서 읽기만 했습니다.
> 조사일 2026-11-29 · 대상 `JEC0387/capston-second` main 313커밋 + 브랜치 15개 + 태그 11개

---

## 1. 대조 방법

| 항목 | 내용 |
|---|---|
| 비교 도구 | `git log --raw`(커밋별 변경 파일), 파일 내용 해시(git blob SHA-1), `git ls-tree` |
| "같은 파일" 판정 | blob SHA가 같으면 **바이트 단위로 완전히 동일한 파일**입니다. 이름이 달라도 같고, 이름이 같아도 내용이 다르면 다릅니다. |
| 비교한 지민님 레포 | `capstone-integration-backup`(비공개, 커밋 334·브랜치 57), `fashion-fit-android`(공개, 커밋 2), `capstone-project`·`projact1-main`·`capstonproject`·`turnit-android`(전부 빈 저장소), `capston-second`(2026-11-29 생성된 **포크**, 팀 원본과 같은 이력) |
| 비교한 팀 레포 | `JEC0387/capston-second` — main 313커밋, 브랜치 `euichan`·`sangyoon`·`feature/shop-catalog-fw`·`apk/*`·`codex/*`·`release/*`, 태그 11개 |
| 커밋 수 집계 기준 | 커밋 작성자 이메일. `scsw02@fsst.cc`(Lee Ji-min) 35건은 지민님 학교 메일 작업분으로 합산 |
| 대용량 클론 | 전체 팩이 413으로 거절되어 `--filter=blob:none` 부분 클론 + 필요한 디렉터리만 sparse checkout |

---

## 2. 커밋 집계 (main 313건)

| 사람 | 저장소 표기 | 커밋 수 |
|---|---|---|
| 정의찬 | `JEC0387`(48) + `정의찬`(26) | **74** |
| 이지민 | `unknown`(143) + `jimnnieo-svg`(48) + `이지민`(1) + `Lee Ji-min`(35) | **227** |
| 손유리 | `youlee8144` | **6** |
| 황상윤 | `tkddbs`(5) + `tkddbs8169`(1) | **6** |
| 합계 | | **313** |

- `unknown`(143)과 `jimnnieo-svg`(48), `이지민`(1)은 **모두 같은 이메일 `jimnnieo@gmail.com`** 입니다. 이름 표기만 다르게 찍힌 것입니다.
- `Lee Ji-min` 35건은 `scsw02@fsst.cc`(학교 메일)이며, 현재 그 메일이 GitHub 계정에 연결돼 있지 않아 기여자 목록에는 따로 잡힙니다.

### `unknown` 143건 검증 결과

| 항목 | 내용 |
|---|---|
| 기간 | 2026-10: 10건 / 2026-11: 133건 (2026-09·12 없음) |
| 변경 파일 합계 | 1,404건 |
| 영역 분포 | 앱 본문 402 · 테스트 313 · 앱 리소스/기타 297 · 문서 168 · 백엔드 158 · CI·도구 62 |
| 내용 성격 | 체형 분석·3D 아바타·가상 피팅(VTON)·인증(P0)·APK 빌드/서명·테스트·핸드오프 문서 — 전부 지민님 담당 영역 |
| 다른 팀원 코드가 섞인 커밋 | **2건** (아래) |
| 나머지 141건 | 지민님 본인 기능·수정·테스트·문서 커밋 |

성격상 본인 창작이 아닌 2건:

| 커밋 | 날짜 | 규모 | 판정 |
|---|---|---|---|
| `5695b3a` "Add teammate source for review" | 2026-10-19 | 파일 276개 | 추가된 276개 중 **274개가 이미 팀 이력에 있던 파일과 바이트 동일** — 팀원 소스를 검토용으로 다시 올린 커밋. 새로 만든 파일 2개(`AndroidManifest.xml`, `libs.versions.toml`)뿐 |
| `745e10d` "backup: security-fixed FashionAI full source 20261025" | 2026-10-25 | 파일 227개(신규 201개) | 신규 201개 중 **193개가 기존 팀 소스와 동일**. 실제 새 파일 8개는 본인 P0 작업(`ManualBodyMeasurements.kt`, `ManualBodyEntryCard.kt`, `backend/naver.py`, `backend/unsplash.py`, `docs/PHASE1_REPORT.md` 등) |

→ 143건은 지민님 작업이 맞지만, **커밋 "건수"로만 보면 이 2건이 각각 200개 넘는 파일을 실어 나르므로 실제 작업량보다 부풀려 보일 수 있습니다.** 문서에서는 이 2건을 "소스 백업·재업로드"로 따로 표시했습니다.

---

## 3. 초기 프로토타입(2026-06) 대조

| 항목 | 지민님 `fashion-fit-android` | 팀 `JEC0387/capston-second` |
|---|---|---|
| 최초 앱 커밋 | **2026-06-09 11:39** `8c72011` "Initial commit" (70개 파일) | **2026-06-11 01:46** `f177ee0` "Add fashion app"(손유리, 117개 파일) |
| 구조 | XML View + Activity 7개(`MainActivity`, `AnalysisActivity`, `ClosetActivity`, `RecommendationActivity`, `ResultActivity`, `OnboardingActivity`, `MyPageActivity`), 하단 내비게이션 | Jetpack Compose 화면 10개 + `navigation/AppNavigation.kt` |
| 패키지 | `com.example.capston` | `com.jeiu.fashionproject` |
| 카메라 | CameraX 1.3.1 미리보기 | Compose 화면 + 이후 CameraX |
| 서버 규격 | Retrofit `ApiService.uploadImage()` — multipart 업로드, `bodyType·confidence·message` 응답 | Retrofit/OkHttp + FastAPI 백엔드 |

**파일 대조 결과 (blob SHA 기준)**

- 지민님 프로토타입 70개 파일 중 팀 레포 이력 전체와 **완전히 동일한 파일은 32개**입니다.
- 그 32개는 전부 **안드로이드 스튜디오 기본 템플릿/IDE·Gradle 파일**입니다:
  `.idea/*`(9) · `app/.gitignore` · `app/proguard-rules.pro` · `ic_launcher_background.xml` · `ic_launcher_foreground.xml` · `mipmap-*` 아이콘 10개 · `values/colors.xml` · `xml/backup_rules.xml` · `xml/data_extraction_rules.xml` · `gradle.properties` · `gradle-daemon-jvm.properties` · `gradle-wrapper.jar` · `gradlew` · `gradlew.bat`
- **코틀린 소스 파일은 하나도 일치하지 않습니다.** 팀 레포 어디에도 `com.example.capston` 패키지 파일은 없습니다.

**결론**: 지민님이 2026-06-09에 만든 프로토타입은 팀 레포에 코드로 병합되지 않았습니다. 팀 레포의 앱은 2026-06-11 손유리 커밋(Compose)에서 시작했고, 두 프로젝트는 화면 구조·언어·패키지가 다릅니다. 다만 **"촬영 → 체형 확인 → 코디 추천 → 옷장" 4단계 흐름과 화면 7개 구성은 지민님 저장소 쪽이 이틀 먼저 기록으로 남아 있습니다.**

---

## 4. 10월 13일 전달 경로 (지민님 작성 → 정의찬 명의 업로드)

지민님 `capstone-integration-backup`의 2026-10-13 커밋 6건이 만든 파일 중 **25개가 같은 날 16:24 정의찬 커밋 `c79c169`에 바이트 동일**하게 들어갔습니다. 그중 지민님이 직접 작성한 파일은 18개이고, 나머지 7개는 황상윤 추천 작업을 통합한 커밋(`5edbc57`)에서 온 파일입니다.

| 지민님 커밋 (KST) | 내용 | 동일하게 들어간 파일 |
|---|---|---|
| `d5c2eae` 10:36 "add wardrobe filters and outfit source selection" | 옷장 관심 옷·상품 카탈로그·코디 소스 선택 | `data/ProductInterestStore.kt`, `data/ShopCatalog.kt`, `recommend/OutfitSources.kt`, `test/OutfitSourcesTest.kt` |
| `eea7004` 08:04 "add body-based clothing size recommendation" | 체형 기반 옷 사이즈 추천 | `recommend/BodySizeRecommendation.kt`, `test/BodySizeRecommendationTest.kt` |
| `f91f317` 08:18 "connect body size recommendation with size charts" | 사이즈표 데모 서버·추천 상태 | `backend/demo_size_chart_server.py`, `backend/SIZE_CHART_DEMO.md`, `backend/tests/test_demo_size_charts.py`, `recommend/SizeRecommendationState.kt`, `test/SizeRecommendationStateTest.kt` |
| `ffa1ac5` 08:33 "add body-aware outfit recommendation" | 체형 인지 코디 점수 | `recommend/BodyAwareOutfitScorer.kt`, `recommend/BodyProfileAnalyzer.kt`, `test/BodyAwareOutfitRecommendationTest.kt` |
| `e4073d7` 09:39 "add privacy controls for body analysis data" | 체형 데이터 동의·세션 | `BODY_DATA_PRIVACY.md`, `data/BodyAnalysisCompletion.kt`, `data/BodyAnalysisSessionStore.kt`, `test/BodyDataPrivacyTest.kt` |
| `5edbc57` 02:50 "wip: continue Sangyoon recommendation integration" | 황상윤 추천 작업 통합(WIP) | 7개(취향 학습·부족 아이템 관련) — 원저자는 황상윤이며 지민님이 통합 |

- 정의찬 커밋 `c79c169`(2026-10-13 16:24)는 파일 80개를 새로 넣었고, 그중 25개가 위 지민님 커밋들과 동일, 나머지는 팀원 코드·통합 산출물입니다.- 즉 **같은 날 오전에 지민님이 커밋한 기능이 오후 통합본 업로드에 그대로 실려 팀 main에 들어갔고, 커밋 작성자만 정의찬으로 남았습니다.**

---

## 5. 날짜 확인 — 10월 20~24일

| 확인 대상 | 10월 20~24일 기록 |
|---|---|
| 팀 레포 `JEC0387/capston-second` (main·브랜치·태그 전체) | **커밋 0건** (10-19 21:35 다음이 10-25 13:14) |
| 지민님 14개 레포 전체 | **커밋 0건** |
| 지민님 Gmail ↔ 정의찬(`wjddmlcks8774@gmail.com`) | **메일 0건** (10/1~11/5 검색) |
| 팀 레포 PR | 10/19 #15 다음이 11/02 #16 — 10/20~24 신규 PR 없음 |
| 팀 레포 docs 안 날짜 표기 | `2026-10-23` 표기 0건 |

→ **10월 23일에는 GitHub·메일 어디에도 흔적이 없습니다.** 실제 기록이 남은 전달 시점은 **10월 13일**(같은 날 오전 커밋 → 오후 통합본)과 **10월 25일**(ZIP 기반 P0/P1 작업, `docs/PHASE1_REPORT.md`에 `capston-second-main (4).zip` 기준이라고 기재)입니다.

---

## 6. 팀 저장소 초기 이력 정정

| 초안 기재 | 실제 |
|---|---|
| "2026-09-22 ~ 09-25 팀 저장소 개설, 앱 · 백엔드 소스 최초 업로드" | 2026-09-22 정의찬 `e9adc33` "Initial commit" = **README.md 1개뿐**. 앱·백엔드 291개 업로드는 **2026-09-25 `688459d`** "Add fashion app (Android) and backend source" |
| (언급 없음) | 팀 레포의 **가장 오래된 커밋은 2026-06-11·06-12 손유리 커밋 3건**(앱 117 → 278 → 280개 파일)이며, 이 계보가 나중에 main에 합쳐졌습니다. 즉 앱 코드의 시작점은 손유리입니다. |
| 정의찬 "2026-10-05 Add files via upload" | 실제로는 `capston_supabase_changes.zip` 1개 업로드(DB 변경 묶음) |

---

## 7. 한계

- 커밋 병합(merge) 커밋은 변경 파일 목록이 남지 않아, PR로만 들어온 파일(예: 지민님 PR #19의 인증 마이그레이션 006·007 등 32개)은 "누가 처음 추가했는지"가 커밋 단위로 드러나지 않습니다.
- ZIP 파일로 주고받은 작업(예: 10-25 `capston-second-main (4).zip`)은 ZIP 안의 파일과 커밋 파일이 같아도 ZIP 자체가 저장소에 남지 않으면 시점 증명이 안 됩니다.
- 카카오톡·대면 전달은 GitHub·메일 기록에 남지 않아 확인할 수 없습니다.
