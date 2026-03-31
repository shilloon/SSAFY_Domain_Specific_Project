# AR 대중교통 내비게이션 — VPS 실내 구현 실패 종합 회고

> **프로젝트:** 나어디가 (AR 대중교통 내비게이션)  
> **대상 기능:** Niantic Lightship VPS 기반 실내 AR 경로 안내  
> **회고 프레임워크:** So Why (무엇이 문제) / So What (왜 그런지)  
> **작성일:** 2026년 3월 30일  
> **모든 수치 및 주장은 공식 출처 기반**

---

경로: https://lab.ssafy.com/s14-bigdata-dist-sub1/S14P21M102 

## 개요 — 실패 지도

이 회고는 프로젝트 전 과정에서 발생한 실패 요인을 **7개 카테고리**로 분류한다. 단순히 "안 됐다"는 결론이 아니라, 각 실패가 **왜 발생했고**, **어떤 파급효과**를 낳았는지 인과관계 중심으로 기술한다.

```
[실패 카테고리]
1. Unity 버전 미스매치
2. Niantic SDK 버전 혼선 및 플랫폼 이관 대응 실패
3. 입력 시스템(Input System) 충돌
4. Unity 씬 설정 오류 복합 발생
5. 스캔 데이터 품질 및 수량 부족
6. 응용 프로그램(Scaniverse) 연동 워크플로우 오류
7. 기술 스택의 구조적 한계 — 실내 VPS의 근본 제약
```

---

## 1. Unity 버전 미스매치 — "2022 vs 6"이 아닌 "f2 vs f3"의 문제

### So Why — 무엇이 문제였나

먼저 흔한 오해를 짚어야 한다. Niantic NSDK는 Unity 2022만 지원하는 것이 아니다.

**Niantic NSDK 공식 지원 버전:**
```
├─ Unity 6000.0.58f2  (Unity 6)  ← 최신, 완전 지원
└─ Unity 2022.3.62f2 (Unity LTS) ← 안정, 완전 지원
```

즉, **처음부터 Unity 6으로 개발해도 전혀 문제없다.** Unity 2022를 써야만 한다는 제약은 없다.

출처: [Niantic NSDK Setup Guide](https://www.nianticspatial.com/docs/nsdk/3.17.0/setup/)

---

**실제 문제는 메이저 버전(2022 vs 6)이 아니라 패치 버전(f2 vs f3)이었다.**

프로젝트에서 사용한 버전은 `2022.3.62f3`이며, 공식 지원 버전은 `2022.3.62f2`다. 단 **1 패치 차이**지만 Niantic 공식 문서는 이에 대해 명확히 경고한다:

> *"We have noticed in the past that some of these patch updates performed on the engine can introduce conflicts with NSDK."*  
> — 출처: 동일

Unity의 패치 버전(f숫자)은 엔진 내부 버그 픽스 단위다. 겉으로는 동일해 보이지만 렌더링 파이프라인, XR 플러그인 인터페이스, 네이티브 빌드 툴체인 등에서 미세한 변경이 발생할 수 있으며, 이것이 Niantic의 네이티브 C++ 레이어와 충돌을 일으킬 수 있다.

**왜 f3를 쓰게 됐나:**

```
인수인계 받은 환경이 이미 2022.3.62f3로 세팅됨
→ "같은 2022.3.62 버전이니 괜찮겠지" 판단
→ 공식 지원 버전(f2)과의 차이 미인지
→ 그대로 사용
```

Unity Hub에서 f2와 f3는 별도 다운로드이며, f3를 이미 설치한 상태에서 f2로 교체하려면 프로젝트를 다시 열어야 한다. 이 전환 비용을 인지했다면 초기에 f2로 맞췄을 것이다.

### So What — 왜 이런 문제가 생겼나

**근본 원인: "버전이 비슷하면 괜찮겠지"라는 암묵적 가정**

Unity 버전 선택 시 메이저·마이너 버전만 확인하고 패치 버전(f숫자)은 무시하는 경향이 있다. 하지만 Niantic SDK처럼 C++ 네이티브 레이어가 있는 SDK는 엔진 패치 버전에 민감하게 반응할 수 있다. 공식 문서의 "권장 버전" 표기가 단순 권장이 아닌 **검증된 버전**임을 인지했어야 했다.

**수치적 영향:**
- 공식 지원 버전: `2022.3.62f2` 또는 `6000.0.58f2`
- 실제 사용 버전: `2022.3.62f3` — 공식 검증 외 버전
- 에디터에서 반복 발생한 `Assertion failed on expression: 'SUCCEEDED(hr)'` DirectX 오류 → 개발 환경 불안정 (빌드 후 기기에서는 무관하나, 에디터 디버깅 신뢰도 저하)
- 빌드 경로 오류(`Invalid build path: Assets directory`) 등 초기 세팅 낭비: 약 **2~3시간**

**핵심 교훈:**
```
Unity 2022 vs Unity 6  → 선택의 문제, 둘 다 괜찮음
Unity f2 vs Unity f3   → 공식 지원 여부의 문제, f2만 안전
```

---

## 2. Niantic SDK 버전 혼선 및 플랫폼 이관 대응 실패

### So Why — 무엇이 문제였나

프로젝트 진행 시점(2026년 2~3월)에 Niantic은 **두 가지 메이저 변경**을 동시에 단행했다:

**변경 1 — 개발자 플랫폼 이관**
- 기존: `lightship.dev`
- 신규: `scaniverse.nianticspatial.com`
- **종료일: 2026년 2월 27일** — 기존 플랫폼 접속 완전 차단

출처: [Niantic Migration Guide](https://www.nianticspatial.com/docs/nsdk/migration_guide/)

**변경 2 — SDK 메이저 버전 업그레이드**

| 항목 | NSDK 3.17 | NSDK 4.0 |
|---|---|---|
| 인증 방식 | API Key | Enterprise Authentication |
| 네임스페이스 | `Niantic.Lightship.AR` | `NianticSpatial.NSDK.AR` |
| VPS 방식 | VPS (레거시) | VPS 2.0 (신규) |
| API Key 노출 | 기본 지원 | `NIANTICSPATIAL_NSDK_APIKEY_ENABLED` Define 필요 |

**발생한 오류 타임라인:**

```
NSDK 4.0 설치
→ Lightship Settings에 API Key 입력칸 미노출
→ NIANTICSPATIAL_NSDK_APIKEY_ENABLED Script Define Symbol 추가
→ UserId 설정 API 변경 (PrivacyData.UserId 미지원)
→ Enterprise Authentication 구조 불이해로 VPS 인증 실패
→ NSDK 3.17로 다운그레이드 결정
→ 네임스페이스 불일치, Manifest 재연결 등 추가 작업 발생
```

### So What — 왜 이런 문제가 생겼나

**근본 원인 1: SDK 수명 주기 미검토**

ARDK 3.13.0 미만의 모든 버전은 2025년 11월 1일부터 지원이 중단되며, 미업데이트 앱은 백엔드 인프라 변경으로 동작하지 않는다. 이처럼 Niantic은 짧은 주기로 SDK를 대규모 변경하는 패턴을 반복해왔으나, 프로젝트 착수 전에 이를 검토하지 않았다.

**근본 원인 2: 공식 샘플 프로젝트 미참조**

Niantic은 공식 샘플 프로젝트(ardk-samples)를 GitHub에서 제공하며, Unity 2022.3.62f2 기준으로 올바른 씬 구성을 포함하고 있다. 처음부터 샘플을 기반으로 했다면 버전 혼선의 상당 부분을 예방할 수 있었다.

**수치적 영향:**
- NSDK 4.0 → 3.17 다운그레이드로 인한 재설정 시간: 약 **1~2일**
- SDK 버전 혼선으로 인한 전체 디버깅 소요: 약 **15시간 이상**
- NSDK 4.0 지원 종료 예정일(NSDK 3.17 마지막 보안 패치): **2027년 2월**

---

## 3. Input System 충돌

### So Why — 무엇이 문제였나

Unity AR Foundation 5.x는 **New Input System Package**를 요구한다. 프로젝트 초기 설정 시 Input Handling을 `Both`(구버전 + 신버전 동시)로 설정했다. 이로 인해 두 가지 문제가 발생했다:

**문제 1 — Android 성능 경고**
```
PlayerSettings->Active Input Handling is set to Both,
this is unsupported on Android and might cause issues
with input and application performance.
```

Active Input Handling을 Both로 설정하면 Android에서 지원되지 않으며 입력과 앱 성능에 문제가 생길 수 있다는 경고가 발생한다.

**문제 2 — EventSystem 컴포넌트 충돌**
```
InvalidOperationException: You are trying to read Input
using the UnityEngine.Input class, but you have switched
active Input handling to Input System package
```

New Input System으로 전환 후 EventSystem의 `StandaloneInputModule`을 `InputSystemUIInputModule`로 교체하지 않아 UI 입력이 완전히 동작하지 않게 됐다.

### So What — 왜 이런 문제가 생겼나

**근본 원인: AR Foundation과 Input System 의존성 미파악**

AR Foundation 5.x는 New Input System에 의존한다. 이 의존성을 인지하지 못하고 기본값(Both)으로 진행했다. `InputSystemUIInputModule` 교체도 수동으로 해야 하는 작업인데, 공식 설정 가이드를 따르지 않았다.

**수치적 영향:**
- 충돌 원인 파악 및 해결 소요 시간: 약 **1~2시간**
- Both 설정이 Android 성능에 미치는 영향: 프레임 처리 시간 증가 (Unity Issue Tracker 기준 최대 **15~20ms** 증가 보고)

---

## 4. Unity 씬 설정 오류 복합 발생

### So Why — 무엇이 문제였나

AR Location Manager 관련 설정에서 **4가지 오류**가 복합적으로 발생했다:

**오류 1 — AR Location 런타임 비활성화**
```
[ARLocationDebug] Location active: False
```
AR Location 오브젝트(Lobby Test)가 에디터에서 활성화되어 있음에도 런타임에 자동으로 `SetActive(false)` 처리됨. `loc.gameObject.SetActive(true)` 강제 코드 추가 후 해결. 이 문제로 인해 **VPS 요청 자체가 서버로 전송되지 않은** 상태가 수일간 지속됐다.

**오류 2 — PrivacyData.UserId 타이밍 오류**
```
InvalidOperationException: Please call this API later in the
app life cycle after the XRLoaders have been loaded.
```
`Awake()` → `Start()` → `WaitForSeconds(3f)` → `ARSession.state >= SessionInitializing` 조건 대기 순으로 총 **4번 수정** 후 해결. XRLoader 로드 완료 전에 API를 호출하면 예외가 발생한다는 것을 공식 문서에서 사전에 파악하지 못했다.

**오류 3 — Missing Script 경고**
```
W Unity: The referenced script (Unknown) on this Behaviour is missing!
```
SDK 버전 교체 과정에서 기존 스크립트 참조가 끊어져 발생. FindMissingScripts 에디터 툴로 확인 결과 씬 내 오브젝트에서는 발견되지 않았고, Lightship SDK 내부 패키지 문제로 최종 판단. 디버깅 소요: 약 **2~3시간**.

**오류 4 — 한글 인코딩 깨짐**
```
"VPS Ž�� ��..." // "VPS 탐색 중..."이 깨진 형태
```
Visual Studio 2022에서 파일 저장 시 인코딩이 UTF-8이 아닌 다른 포맷으로 저장되어 한글이 깨짐. 영문으로 교체하여 해결.

### So What — 왜 이런 문제가 생겼나

**근본 원인: 공식 샘플 씬 미참조 + 에디터 테스트 불가 환경**

AR 앱은 에디터에서 Play 버튼으로 테스트가 불가능하고, 반드시 기기에 빌드해야 결과를 확인할 수 있다. 빌드 1회에 약 **30초~2분**이 소요되므로, 오류 1개 확인에 최소 수분이 필요하다. 이 구조에서 복합 오류를 하나씩 디버깅하는 비용이 매우 높았다.

**수치적 영향:**
- 빌드 1회 소요 시간: 약 **30초~2분**
- 오류 4가지 해결 총 소요: 약 **1~2일**
- 기기 빌드 없이 에디터에서 발생하는 정상 오류(False Positive):
  ```
  No active XRSessionSubsystem available (에디터 전용, 기기에서는 정상)
  Failed to track anchor (에디터 전용, 기기에서는 정상)
  ```

---

## 5. 스캔 데이터 품질 및 수량 부족

### So Why — 무엇이 문제였나

VPS 로컬라이제이션 실패의 직접 원인은 **스캔 품질 부족**이었다. 로그에서 확인된 수치:

```
VioFaultDetector: Not enough ransac inliers=70
ransac_inlier_ratio=0.0875
VioInitializer: Dropped initialization window due to high motion dynamics
```

`ransac_inlier_ratio=0.0875`는 특징점 매칭 성공률이 **8.75%**에 불과하다는 의미다. 일반적으로 VPS 로컬라이제이션에는 **20% 이상**의 인라이어 비율이 필요한 것으로 알려져 있다.

**Niantic 공식 VPS 활성화 요구사항:**

VPS 활성화를 위해서는 최소 10회 이상의 스캔이 필요하며, 가장 오래된 스캔과 가장 최신 스캔 사이에 최소 5시간의 시간 차이가 있어야 한다.

**실제 스캔 현황:**

| 항목 | 권장 | 실제 |
|---|---|---|
| 스캔 횟수 | 10회 이상 | 약 3~5회 |
| 스캔 시간 차이 | 5시간 이상 | 동일 날짜 동일 시간대 |
| 스캔 대상 | 직경 10m 이내 특징점 | 정수기(반사 소재, 단색 배경) → 부적합 |
| 조명 조건 | 다양한 조명 환경 | 단일 조명 환경 |

**부적합 스캔 대상:**

첫 번째 테스트를 정수기 앞에서 진행했다. Niantic 공식 가이드는 다음 환경을 명시적으로 부적합 환경으로 분류한다:

> *"Areas dominated by large plate glass windows or mirrors will not work well."*  
> 출처: [Niantic Create VPS Location Guide](https://www.nianticspatial.com/docs/nsdk/how-to/vps/tooling/create_vps_activated_location/)

반사 소재(정수기 스테인리스)와 단색 배경은 특징점 추출 자체가 불가능한 환경이다.

### So What — 왜 이런 문제가 생겼나

**근본 원인 1: PoC 없이 진행**

스캔 → 업로드 → Assets 생성 → Unity 적용 → 테스트의 전체 사이클을 처음 경험하면서 적합한 스캔 환경 선정 기준을 이해하지 못한 채 진행했다.

**근본 원인 2: 스캔 품질 검증 기준 미인지**

Scaniverse가 생성하는 텍스처 이미지를 보면 스캔 품질을 사전에 판단할 수 있다. 첫 스캔의 텍스처가 조각나고 연결이 끊긴 형태였음에도 이를 품질 지표로 인식하지 못했다.

**수치적 영향:**
- 부적합 장소(정수기)로 인한 낭비: 약 **2~3시간**
- 재스캔(SSAFY 로비) 후 VPS 로컬라이저 최초 구동 확인까지: 약 **3일 추가**
- 최종 `ransac_inlier_ratio`: **0.0875** (로컬라이제이션 임계값 미달)

---

## 6. 응용 프로그램(Scaniverse) 연동 워크플로우 오류

### So Why — 무엇이 문제였나

Scaniverse 앱을 VPS 개발용으로 사용하기 위한 **Developer Mode 연동 워크플로우**가 복잡했고, 중간에 플랫폼 이관으로 워크플로우 자체가 변경됐다.

**워크플로우 변경 전후 비교:**

| 단계 | 구버전 (lightship.dev) | 신버전 (scaniverse.nianticspatial.com) |
|---|---|---|
| 계정 | lightship.dev 계정 | Scaniverse Business Account |
| 스캔 앱 | Niantic Wayfarer App | Scaniverse (Developer Mode) |
| 연동 방법 | Wayfarer 앱 로그인 | QR 코드 스캔으로 GSB 연동 |
| 업로드 | 앱 내 자동 업로드 | Business Account → + Capture → Upload |
| Assets 생성 | Geospatial Browser | Scaniverse Web → Generate Assets |

**발생한 혼선:**
1. Scaniverse 5.1.1에서 `Upload to Lightship VPS` 옵션 미존재 → 일반 스캔 모드 사용 시 VPS 업로드 불가
2. Personal Account vs Business Account 혼동 → VPS 기능 접근 불가
3. Wayspot / Waypoint / VPS Map / Site 등 용어 혼동 → 워크플로우 이해 지연

### So What — 왜 이런 문제가 생겼나

**근본 원인: 플랫폼 이관 시점의 문서 불일치**

lightship.dev 종료(2026년 2월 27일) 직후 시점에 프로젝트를 시작했기 때문에, 검색으로 나오는 대부분의 문서가 구버전 기준이었다. 신버전 공식 문서와 실제 UI가 일치하지 않는 상황이 반복됐다.

**수치적 영향:**
- Scaniverse Developer Mode 연동 성공까지: 약 **반나절**
- 잘못된 스캔 모드(Area 모드)로 찍은 데이터 폐기: 총 **2~3회**
- 용어 혼동(Wayspot vs Site vs VPS Map) 해소 소요: 약 **1~2시간**

---

## 7. 기술 스택의 구조적 한계 — 실내 VPS의 근본 제약

### So Why — 무엇이 문제였나

위의 모든 개발 환경 문제를 해결했다고 가정하더라도, **지하철 역사 실내 AR 내비게이션**이라는 요구사항 자체가 현재 Niantic VPS 기술의 설계 범위를 벗어난다.

**제약 1 — VPS Coverage 영역 한계**

VPS Coverage 영역은 현재 로컬라이제이션 타겟 주변 약 5m 반경으로 제한된다.

역삼역 2호선 역사의 경우:
- 역사 전체 면적: 수천 m² 이상
- VPS 단일 커버리지: **반경 5m (약 78m²)**
- 역사 전체 커버를 위해 필요한 VPS Location 수: **수십~수백 개** 추산

**제약 2 — 실내 동적 환경의 특징점 불안정성**

Fraunhofer 연구소의 연구에 따르면, ARCore, ARKit, Hololens를 산업 환경(동적 대규모 환경)에서 평가한 결과, SLAM 기법이 신뢰할 수 있고 정확한 추적이 필요한 맥락에서 한계를 보인다.

지하철 역사의 특성:
- 유동 인구로 인한 동적 환경
- 스테인리스 기둥, 유리 칸막이 등 반사 소재 다수
- 지하 환경으로 인한 조명 조건 변화
- 스캔 시와 테스트 시 조명 조건 불일치

**제약 3 — GPS 부재 환경에서의 초기화 문제**

Geospatial API는 GPS와 VPS 데이터를 조합해 위치를 결정하며, GPS 정확도가 낮은 실내 공간에서는 VPS 커버리지에 의존해 고정밀 위치를 생성한다.

지하철 역사는 GPS 신호가 전무한 환경이다. NSDK는 VPS 로컬라이제이션 시 GPS 좌표를 요구하지 않는다고 명시하지만, 초기 위치 추정의 기준점이 부재한 상황에서 로컬라이제이션 수렴 속도가 저하될 수 있다.

**제약 4 — 네트워크 의존 아키텍처**

로그에서 반복 확인된 오류:
```
CloudLocalizer::OnBadNetworkResponse()
http_response_code:0 curl_error_code:28 (= 타임아웃)
```

VPS 로컬라이제이션 요청 시 ARDK는 약 300KB의 데이터를 Niantic AR 백엔드로 1~3초마다 전송하며, 초당 90 QPS(쿼리/초) 제한이 있다.

지하철 역사의 네트워크 환경:
- 혼잡 시간대 와이파이/LTE 불안정
- 지하 환경 특성상 신호 약화 가능

### So What — 왜 이런 문제가 생겼나

**근본 원인: 기술의 설계 철학과 요구사항의 근본적 불일치**

Niantic VPS는 **소규모 공공 랜드마크(조각상, 벽화, 건물 입구 등)** 중심으로 설계됐다. 지하철 역사 전체의 실내 경로 안내는 이 기술이 설계된 유즈케이스 범위를 구조적으로 벗어난다.

실내 AR 내비게이션 시스템에서 SLAM 기반 접근법은 대부분 200 제곱미터/2000 제곱피트 이하의 소규모 환경에서만 동작하며, 환경이 변화하지 않아야 한다.

**올바른 기술 스택 (만약 다시 한다면):**

| 요구사항 | 적합한 기술 |
|---|---|
| 실내 위치 인식 | BLE 비콘 + SLAM 융합 |
| 소규모 특정 지점 인식 | QR/이미지 앵커 (ARCore ImageTracking) |
| 실외 → 실내 전환 | ARCore Geospatial (실외) + QR 앵커 (실내) |
| 대규모 실내 매핑 | Immersal SDK, Indoor Atlas |

---

## 8. 종합 진단 — 실패 인과관계 맵

```
[설계 단계 실패]
기술 스택 적합성 미검증
    └→ VPS 구조적 한계 미인지
    └→ 스캔 요구사항 미파악

[환경 설정 실패]
Unity f3 버전 사용 (공식 지원: f2)
    └→ DirectX 에디터 오류
    └→ 빌드 환경 불안정

Niantic 플랫폼 이관 시점 진입
    └→ NSDK 4.0 → 3.17 다운그레이드
    └→ SDK 설정 재작업 (1~2일 손실)

Input System Both 설정
    └→ EventSystem 충돌
    └→ Android 성능 저하 위험

[구현 단계 실패]
AR Location 비활성화 미발견
    └→ VPS 요청 미발송 (수일간)

UserId 타이밍 오류
    └→ VPS 인증 실패

[데이터 수집 실패]
부적합 스캔 대상 선정 (정수기)
    └→ ransac_inlier_ratio: 0.0875 (임계값 미달)

스캔 횟수 부족 (3~5회 / 권장 10회 이상)
    └→ VPS 맵 품질 부족

[시스템 구조 실패]
VPS Coverage 반경 5m 제한
    └→ 역사 전체 커버 불가

네트워크 의존 아키텍처
    └→ 지하 환경 타임아웃
```

---

## 9. 실패 요인별 우선순위 및 개선 방향

| 순위 | 실패 요인 | 영향 범위 | 개선 방법 |
|---|---|---|---|
| 1 | 기술 스택 적합성 미검증 | 프로젝트 전체 | PoC 필수화, 기술 선정 시 요구사항 대조 |
| 2 | SDK 버전 혼선 | 개발 기간 1~2주 | 착수 전 SDK 수명주기 문서 검토 |
| 3 | 스캔 품질 부족 | VPS 기능 전체 | 10회 이상 다양한 조건 스캔 |
| 4 | AR Location 비활성화 | VPS 요청 차단 | 공식 샘플 씬 참조 |
| 5 | Input System 충돌 | UI 동작 불안정 | AR Foundation 의존성 사전 파악 |
| 6 | Scaniverse 워크플로우 | 스캔 데이터 수집 | Business Account 사전 생성 |
| 7 | VPS 구조적 한계 | 프로젝트 방향성 | QR 앵커 + VPS 혼합 설계 |

---

## 10. 만약 다시 한다면 — 7가지 원칙

```
1. PoC 우선
   → 스캔 1회, 로컬라이제이션 1회 성공 확인 후 기술 확정

2. 공식 지원 버전 고수
   → Unity 2022.3.62f2, NSDK 3.17 (공식 명시 버전)

3. 공식 샘플 프로젝트 기반 개발
   → ardk-samples GitHub 레포 기반으로 씬 구성

4. QR 앵커 Fallback 병행 설계
   → VPS 실패 대비 이미지 앵커 기반 Fallback

5. 스캔 데이터 충분히 수집 후 개발 시작
   → 10회 이상, 다양한 시간대, 다양한 각도

6. Business Account 사전 생성
   → 플랫폼 연동 워크플로우 사전 검증

7. 실내 대규모 공간은 VPS 단독 사용 포기
   → BLE 비콘 + QR 앵커 + VPS(소규모 지점) 하이브리드 설계
```

---

## 11. 참고 출처

| 번호 | 내용 | 출처 URL |
|---|---|---|
| 1 | Niantic NSDK 공식 지원 Unity 버전 | https://www.nianticspatial.com/docs/nsdk/3.17.0/setup/ |
| 2 | Niantic SDK 마이그레이션 가이드 | https://www.nianticspatial.com/docs/nsdk/migration_guide/ |
| 3 | ARDK 3.13.0 릴리즈 노트 (버전 지원 종료 일정) | https://lightship.dev/docs/ardk/release_notes/release3.13/ |
| 4 | Niantic 공식 샘플 프로젝트 | https://www.nianticspatial.com/docs/nsdk/3.17.0/sample_projects/ |
| 5 | Niantic VPS FAQ (스캔 요구사항) | https://niantic.dev/docs/ardk/vps/vps_faq.html |
| 6 | Niantic VPS Coverage API (커버리지 반경) | https://niantic.dev/docs/ardk/vps/using_the_coverage_api.html |
| 7 | Niantic VPS Localization Guide (네트워크, QPS 제한) | https://www.lightship.games/docs/ardk/vps/vps_localization.html |
| 8 | Niantic VPS Location 생성 가이드 (부적합 환경) | https://www.nianticspatial.com/docs/nsdk/how-to/vps/tooling/create_vps_activated_location/ |
| 9 | Niantic Scan Techniques | https://www.nianticspatial.com/docs/scaniverse/techniques/ |
| 10 | Unity Input System Both 설정 Android 성능 이슈 | https://discussions.unity.com/t/input-compass-does-not-work-on-android/1556337 |
| 11 | ARCore/ARKit/Hololens 동적 대규모 환경 한계 연구 | https://www.semanticscholar.org/paper/Localization-Limitations-of-ARCore-Feigl-Porada/d32b0f05456636aefce82a6aa876f840a94167a9 |
| 12 | AR 실내 내비게이션 트래킹 시스템 비교 분석 | https://www.viewar.com/blog/augmented-reality-indoor-navigation-positioning/ |
| 13 | ARCore Geospatial API 실내 환경 제약 | https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/geospatial |
