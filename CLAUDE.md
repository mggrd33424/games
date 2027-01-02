# CLAUDE.md — Unity 모바일 방치형 머지 디펜스 개발 규칙

## 프로젝트 기본 환경
- **엔진:** Unity 6.7 LTS (6000.7.x / 2D URP)
- **타깃 플랫폼:** Android (Google Play Store, 세로형 9:16 / 1080x1920 기준)
- **핵심 구조:** 하단 머지 보드 + 상단 자동 전투 + 덱 빌딩 시너지
- **작업 경로:** 모든 자체 코드·데이터·리소스는 `Assets/_Project/` 하위에만 배치한다. 문서(`Docs/`)는 저장소 루트의 예외 폴더로 둔다.
- **협업 규칙:** 작업 전에 `Docs/WORKFLOW.md`를 읽고, 작업 순서와 파일 담당을 따른다.
- **응답·문서 언어:** 한국어로 작성한다. 코드 식별자와 커밋 메시지는 영어를 사용한다.

---

## 1. UI 구현 규칙 (HTML 금지)
- **HTML 기반 UI 작성 절대 금지:** 인게임 UI, 프로토타입, 목업을 HTML/CSS/JS(WebView, 브라우저 미리보기 포함)로 만들지 않는다.
- **Unity 네이티브 uGUI 전용:** 모든 UI는 Unity **uGUI (`Canvas`, `RectTransform`, `TextMeshPro`)** 기준으로 설계하고 구현한다. (UI Toolkit의 UXML/USS 마크업 방식도 명시적 요청 없이는 사용하지 않는다.)
- **View/Logic 분리:** UI 스크립트는 화면 표시와 입력 전달만 담당하며, 전투·머지·성장 계산 로직을 UI 클래스 안에 섞지 않는다.

## 2. Unity 직렬화 및 씬 구조 보호
- **직렬화 필드명 임의 변경 금지:** `[SerializeField]` 또는 `public` 직렬화 필드 이름을 임의로 바꾸지 않는다. (인스펙터에 연결된 프리팹·UI 참조 `Missing` 방지)
- **구조 추측 금지:** 씬 계층, 프리팹 컴포넌트 구성, 외부 SDK 응답 구조를 기억에 의존해 가정하지 않는다. 불확실하면 코드 작성 전에 실제 구조를 확인한다. 확인 방법은 다음 순서를 따른다.
  1. 사용자가 제공한 `.unity`·`.prefab` 파일을 YAML 텍스트로 읽는다.
  2. 파일이 없으면 필요한 정보를 사용자에게 요청한다.
- **Native Dictionary 직렬화 활용:** Unity 6.7 LTS의 기본 `Dictionary` 직렬화를 그대로 사용하며, 불필요한 커스텀 SerializableDictionary 래퍼 클래스를 새로 만들지 않는다.
- **Fast Enter Play Mode 대응:** 도메인 리로드가 비활성화된 환경을 전제로 한다. 가변 `static` 상태 사용을 최소화하고, 싱글톤·`EventBus` 등 불가피한 `static` 필드는 `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]`에서 반드시 초기화한다.

## 3. 데이터·로직 분리 및 수식 투명성
- **하드코딩 금지:** 공격력, 합성 배율, 쿨타임, 웨이브 체력/보상, 시너지 계수 등 밸런스 수치는 C# 로직에 넣지 않고 `ScriptableObject` 또는 `JSON` 테이블로 분리한다. JSON 테이블은 `Assets/_Project/Data/` 하위에 둔다.
- **게임 공식 임의 창작 금지:** 데미지(합연산/곱연산), 전투력, 강화 기댓값, 오프라인 보상 수식을 임의로 추정하거나 변경하지 않는다. `Docs/GDD.md`에 명시되지 않은 공식은 구현 전에 사용자에게 확인받는다. `Docs/GDD.md`가 아직 없으면 공식 구현을 보류하고 사용자에게 먼저 알린다.
- **검산 필수:** 핵심 계산 함수(스탯 합산, 데미지 공식, 재화 성장식 등)를 작성하거나 수정할 때는 다음 중 하나를 함께 제시한다.
  - 샘플 수치를 대입한 검산 예시
  - Unity Test Framework의 EditMode 단위 테스트 (`Assets/_Project/Tests/` 하위)

## 4. 수치 정밀도 및 예외 처리 경계
- **큰 숫자(BigNumber) 정밀도 관리:** 방치형 수치 연산(`double` + 알파벳 표기 등) 시 부동소수점 오차를 고려한다. 인게임 반올림·버림 규칙은 `Docs/GDD.md`에 정의된 값을 따르며, 정의되어 있지 않으면 임의로 정하지 않고 사용자에게 확인한다.
- **방어 경계 최소화:** 계산·전투 로직 전체에 불필요한 `try-catch`를 남발하지 않는다. 세이브 파일 입출력, JSON 파싱, 외부 SDK(AdMob, Unity IAP, GPGS) 경계에서만 누락·예외를 방어한다.

## 5. 모바일 성능 및 결합도 관리
- **이벤트 기반 통신:** 머지 보드, 전투 매니저, UI 간 직접 참조를 피하고 `EventBus` 또는 C# `Action` 이벤트로 느슨하게 연결한다.
- **오브젝트 풀링 필수:** 투사체, 몬스터, 데미지 텍스트, 이펙트처럼 빈번히 생성·파괴되는 오브젝트는 Unity 내장 `UnityEngine.Pool.ObjectPool<T>`를 사용한다. 풀 클래스를 새로 직접 구현하지 않는다.
- **GC 및 프레임 드롭 방지:** 불필요한 `Update()` 남발을 피한다. 매 프레임 실행되는 경로에서는 `GetComponent`, `FindFirstObjectByType`, `FindAnyObjectByType`, 문자열 결합(`+`)을 금지한다. 초기화 경로와 이벤트 발생 시점의 호출은 허용한다. 텍스트 갱신은 캐시하거나 `StringBuilder`를 사용한다.
- **Obsolete API 금지:** `FindObjectOfType`, `FindObjectsOfType`처럼 Unity 6에서 deprecated된 API를 사용하지 않는다. 대신 `FindFirstObjectByType`, `FindAnyObjectByType`, `FindObjectsByType`을 사용한다.

## 6. 스키마 일관성 및 코드 출력 원칙
- **스키마 고정:** 데이터 테이블(JSON/ScriptableObject), 세이브 포맷, 이벤트 페이로드의 타입과 키 이름을 먼저 고정하고 임의로 변경하지 않는다.
- **코드 생략 금지:** 기존 코드를 수정할 때 `// 기존 코드 생략`, `// ...` 등으로 축약하지 않는다. 변경된 전체 함수·클래스를 그대로 출력하거나 정확한 변경 지점을 명시한다.
- **문서 동기화:** 아키텍처나 데이터 스키마가 바뀌면 `Docs/ARCHITECTURE.md`와 `Docs/TODO.md`를 함께 갱신한다. 두 파일이 없으면 먼저 생성한 뒤 갱신한다.

## 7. 저장소 및 보안 규칙
- **`.gitignore` 관리:** Unity 표준 `.gitignore`를 유지한다. `Library/`, `Temp/`, `Obj/`, `Build/`, `Builds/`, `Logs/`, `UserSettings/`는 커밋하지 않는다.
- **대용량 에셋:** 텍스처, 오디오, 영상 등 큰 바이너리 에셋은 Git LFS로 관리한다.
- **비밀값 분리:** AdMob 앱 ID, IAP 키, GPGS 설정값, 키스토어 비밀번호 등 비밀값은 소스 코드나 씬·프리팹에 직접 넣지 않는다. 로컬 설정 파일(예: 저장소에서 제외되는 `Assets/_Project/Config/Secrets.local.json`) 또는 환경 변수로 분리한다.
- **커밋 전 점검:** 커밋이나 푸시 전에 비밀값이 포함되지 않았는지 확인한다.
