# ARCHITECTURE.md — 데이터 스키마와 구조

> **상태:** M1 데이터 스키마 v1과 코드 설계 확정. 밸런스 수치는 조정 중이며 설계에는 영향이 없습니다.
> **기준:** 공식은 `GDD.md` 8장을 따릅니다. 이 문서의 숫자는 모두 **형식 설명용 샘플**이며 확정 밸런스가 아닙니다.

## 1. 공통 규칙

- 밸런스 데이터는 `Assets/_Project/Data/`의 JSON 파일로 둡니다. 파일 이름은 `snake_case`, 키는 `camelCase`, ID와 열거형 값은 `PascalCase` 문자열입니다.
- JSON 파싱은 Newtonsoft Json(`com.unity.nuget.newtonsoft-json`)을 사용합니다. 열거형을 문자열로 읽기 위해서입니다.
- 모든 파일의 최상위에 `schemaVersion`(int)을 둡니다.
- 비율은 소수로 적습니다. `0.05`는 5%입니다.
- 시간은 초 단위이며 키 이름을 `Seconds`로 끝냅니다.
- 키 이름과 타입은 클로드가 관리합니다. 수치를 채우면서 키를 추가하거나 바꾸지 않습니다.

## 2. 공식을 바꿀 수 있게 하는 구조

| 바꾸고 싶은 것 | 고칠 곳 |
|---|---|
| 수치 | JSON 값 |
| 성장 곡선 종류 (예: 부적 배율 지수형 → 선형) | JSON의 `curve.type`과 해당 값 |
| % 증폭 종류 추가 | `modifiers.json`에 항목 추가. 새로운 적용 대상이나 조건이 필요할 때만 코드 수정 |
| 최종 데미지의 결합 방식 (곱하기 ↔ 더하기) | 데미지 계산 클래스 한 곳과 테스트 |

- 데미지 계산은 한 클래스에서만 합니다. 다른 곳에서 공격력을 직접 곱하지 않습니다.
- 세이브에는 계산 결과를 저장하지 않습니다.

## 3. 공통 타입

### 3.1 `BigNumber`
- `mantissa`(double), `exponent`(long). 0이 아니면 `1 <= |mantissa| < 10`, 0은 `{0, 0}`입니다.
- 내부 연산에서는 반올림하지 않습니다.
- JSON에는 `{ "mantissa": 1.25, "exponent": 3 }`으로 저장합니다.
- 큰 거듭제곱은 `log10`으로 계산해 `double` 범위를 넘지 않게 합니다.

### 3.2 `Curve`

`x`는 시작점에서 지난 레벨 수입니다. 능력치는 `x = L`(0레벨 시작), 부적은 `x = L - 1`(1레벨 시작)입니다.

| `type` | 공식 | 사용하는 키 |
|---|---|---|
| `Linear` | `baseValue + increment × x` | `baseValue`, `increment` |
| `Power` | `baseValue + increment × x^exponent` | `baseValue`, `increment`, `exponent` |
| `Exponential` | `baseValue × growthRate^x` | `baseValue`, `growthRate` |
| `LinearMilestone` | `(baseValue + increment × x) × milestoneMultiplier^⌊x / milestoneInterval⌋` | `baseValue`, `increment`, `milestoneInterval`, `milestoneMultiplier` |

- `milestoneInterval`은 int, 나머지는 double입니다.
- 사용하지 않는 키는 적지 않습니다. 사용하는 키가 빠지면 로드할 때 오류를 냅니다.
- 결과 타입은 `BigNumber`입니다.

### 3.3 `StageScaling`

| 키 | 타입 | 설명 |
|---|---|---|
| `baseValue` | double | `S = 1`의 기본값 |
| `roundGrowthRates` | double[] | 난이도 순번별로 라운드마다 곱하는 값. 순번이 배열보다 크면 마지막 값을 사용 |
| `stageMultiplier` | double | 스테이지(10라운드)마다 곱하는 값 |
| `tierMultiplier` | double | 단계(100라운드)마다 곱하는 값 |
| `difficultyMultiplier` | double | 난이도마다 곱하는 값 |
| `typeMultipliers` | object | `normal`, `elite`, `midBoss`, `boss` (모두 double) |

계산식 (`D` = 난이도 순번, 월드를 넘어 계속 증가):

```
value(S) = baseValue × P(S) × stageMultiplier^⌊(S-1)/10⌋ × tierMultiplier^⌊(S-1)/100⌋
           × difficultyMultiplier^D(S) × typeMultiplier
P(1) = 1,  P(S) = P(S-1) × roundGrowthRates[D(S)]
```

`P(S)`는 라운드마다 반복 계산하지 않습니다. 난이도 구간별 `라운드 수 × log10(증가율)`의 누적합을 로드할 때 한 번 만들어 두고 사용합니다.

## 4. 데이터 파일

### 4.1 `stats.json`

`stats` 배열의 항목입니다.

| 키 | 타입 | 설명 |
|---|---|---|
| `id` | string | 아래 목록의 ID |
| `group` | string | `Core`, `Quick`, `Talisman` |
| `maxLevel` | int | `0`이면 상한 없음 |
| `curve` | Curve | 능력치 값 |
| `baseCost` | double | 0레벨에서 1레벨로 가는 비용 |
| `costGrowthRate` | double | 반드시 1보다 커야 함 |

| `id` | `group` | 값의 의미 |
|---|---|---|
| `AttackPower` | Core | 기본공격력 |
| `MaxHp` | Core | 최대 체력 |
| `AttackSpeed` | Quick | 공격속도 배율 (`1.0` = 기본) |
| `CritChance` | Quick | 치명타 확률 |
| `CritDamage` | Quick | 치명타 배율 (`2.0` = 2배) |
| `HpRegenRate` | Quick | 초당 회복하는 최대 체력 비율 |
| `DoubleShotChance` | Quick | 더블샷(+1발) 확률 |
| `TripleShotChance` | Quick | 트리플샷(+2발) 확률. 더블샷과 독립 판정 |
| `ChargeStackCap` | Talisman | 충전 스택 상한 (정수) |
| `ChargeTimeSeconds` | Talisman | 스택 1개 충전 시간. `increment`는 음수이며 최대 레벨에서도 0보다 커야 함 |

- 부적 제작레벨과 보드 칸 수는 엽전으로 올리지 않으므로 이 파일에 넣지 않습니다. 보드는 4.2를 따르고, 제작레벨의 데이터 형식은 특별 서고 방식이 정해지면 추가합니다.
- `ChargeStackCap`, `ChargeTimeSeconds`는 올리는 방법이 `[미정]`이라 비용 키가 바뀔 수 있습니다.
- `Core`는 `LinearMilestone`, 나머지는 `Linear`를 기준으로 합니다.
- 확률은 최대 레벨에서도 1을 넘지 않아야 합니다.
- 고급 능력치 탭 해금 조건은 `Core`와 `Quick` 전 항목 최대 레벨입니다.

```json
{
  "schemaVersion": 1,
  "stats": [
    {
      "id": "AttackPower",
      "group": "Core",
      "maxLevel": 50000,
      "curve": {
        "type": "LinearMilestone",
        "baseValue": 10,
        "increment": 1,
        "milestoneInterval": 500,
        "milestoneMultiplier": 2
      },
      "baseCost": 10,
      "costGrowthRate": 1.004
    }
  ]
}
```

### 4.2 `talisman.json`

| 키 | 타입 | 설명 |
|---|---|---|
| `powerCurve` | Curve | 부적 배율. `1레벨 = 1.0`을 권장 |
| `visualCycleLength` | int | 외형 순환 길이 N |
| `boardColumns` | int | 보드 가로 칸 수. `7` |
| `boardRows` | int | 보드 세로 칸 수. `6` |
| `initialSlotCount` | int | 처음 열려 있는 칸 수. `7` |

- 나머지 칸은 월광석으로 하나씩 엽니다. 칸별 가격 키는 가격이 정해지면 추가합니다.

```json
{
  "schemaVersion": 1,
  "powerCurve": { "type": "Exponential", "baseValue": 1.0, "growthRate": 1.1 },
  "visualCycleLength": 24,
  "boardColumns": 7,
  "boardRows": 6,
  "initialSlotCount": 7
}
```

### 4.3 `modifiers.json`

`modifiers` 배열의 항목입니다. 같은 `id`에 들어온 %는 더하고, 다른 `id`끼리는 곱합니다.

| 키 | 타입 | 설명 |
|---|---|---|
| `id` | string | M1: `AttackAmp`, `GoldGain` |
| `target` | string | `Damage`, `GoldReward` |
| `condition` | string | `Always` |
| `baseBonus` | double | 기본 보너스. M1 기본값 0 |

```json
{
  "schemaVersion": 1,
  "modifiers": [
    { "id": "AttackAmp", "target": "Damage", "condition": "Always", "baseBonus": 0 },
    { "id": "GoldGain", "target": "GoldReward", "condition": "Always", "baseBonus": 0 }
  ]
}
```

### 4.4 `stages.json`

| 키 | 타입 | 설명 |
|---|---|---|
| `difficulties` | array | `id`(string), `tierCount`(int, 단계 수). 모든 월드가 같은 목록을 사용 |
| `hp` | StageScaling | 몬스터 체력 |
| `attack` | StageScaling | 몬스터 공격력 |
| `gold` | StageScaling | 엽전 획득량 |

- `id`는 순서대로 `Easy`, `Normal`, `Hard`, `VeryHard`, `Hell`, `Ascetic`입니다.
- 한 스테이지는 10라운드, 한 단계는 10스테이지(100라운드), 중간보스는 `X-5`, 보스는 `X-10`으로 고정합니다. 이 값은 게임 규칙이므로 밸런스 수치로 다루지 않습니다.

```json
{
  "schemaVersion": 1,
  "difficulties": [
    {
      "id": "Easy",
      "tierCount": 5
    },
    {
      "id": "Normal",
      "tierCount": 5
    },
    {
      "id": "Hard",
      "tierCount": 5
    },
    {
      "id": "VeryHard",
      "tierCount": 5
    },
    {
      "id": "Hell",
      "tierCount": 10
    },
    {
      "id": "Ascetic",
      "tierCount": 10
    }
  ],
  "hp": {
    "baseValue": 100,
    "roundGrowthRates": [1.1, 1.05, 1.05, 1.05, 1.05, 1.05],
    "stageMultiplier": 1.5,
    "tierMultiplier": 3.0,
    "difficultyMultiplier": 2.0,
    "typeMultipliers": {
      "normal": 1,
      "elite": 3,
      "midBoss": 10,
      "boss": 20
    }
  },
  "attack": {
    "baseValue": 10,
    "roundGrowthRates": [1.1, 1.05, 1.05, 1.05, 1.05, 1.05],
    "stageMultiplier": 1.2,
    "tierMultiplier": 2.0,
    "difficultyMultiplier": 2.0,
    "typeMultipliers": {
      "normal": 1,
      "elite": 2,
      "midBoss": 3,
      "boss": 5
    }
  },
  "gold": {
    "baseValue": 10,
    "roundGrowthRates": [1.1, 1.05, 1.05, 1.05, 1.05, 1.05],
    "stageMultiplier": 1.3,
    "tierMultiplier": 2.0,
    "difficultyMultiplier": 2.0,
    "typeMultipliers": {
      "normal": 1,
      "elite": 5,
      "midBoss": 10,
      "boss": 20
    }
  }
}
```

### 4.5 `combat.json`

| 키 | 타입 | 설명 |
|---|---|---|
| `baseAttackIntervalSeconds` | double | 사서의 기본 공격 간격. 실제 간격 = 이 값 ÷ `AttackSpeed` |
| `projectileSpeed` | double | 투사체 속도 (월드 단위/초) |
| `enemySpawnDistance` | double | 사서와 몬스터 등장 위치 사이의 거리 (월드 단위) |
| `normalEnemyCount` | int | 라운드당 잡몹 수 |
| `spawnIntervalSeconds` | double | 잡몹 등장 간격 |
| `finalEnemySpawnDelaySeconds` | double | 라운드 시작 후 마지막 적이 등장하는 시점 |
| `enemyTypes` | object | `normal`, `elite`, `midBoss`, `boss`별 `moveSpeed`(double), `attackIntervalSeconds`(double) |

- `elite`, `midBoss`, `boss`의 `moveSpeed`는 `normal`보다 작아야 합니다.

```json
{
  "schemaVersion": 1,
  "baseAttackIntervalSeconds": 1.0,
  "projectileSpeed": 10.0,
  "enemySpawnDistance": 5.0,
  "normalEnemyCount": 10,
  "spawnIntervalSeconds": 0.5,
  "finalEnemySpawnDelaySeconds": 1.0,
  "enemyTypes": {
    "normal": { "moveSpeed": 2.0, "attackIntervalSeconds": 1.0 },
    "elite": { "moveSpeed": 1.5, "attackIntervalSeconds": 1.0 },
    "midBoss": { "moveSpeed": 1.2, "attackIntervalSeconds": 1.5 },
    "boss": { "moveSpeed": 1.0, "attackIntervalSeconds": 2.0 }
  }
}
```

### 4.6 `number_format.json`

| 키 | 타입 | 설명 |
|---|---|---|
| `unitBase` | int | `1000` |
| `displayDecimals` | int | `2` |

- 1,000 미만은 정수로 표시하고, 이후 `A`~`Z`, `AA`, `AB` 순서입니다.
- 보유 재화·보상·데미지는 버림, 비용은 올림합니다.
- 올림 결과가 1,000이 되면 다음 단위로 넘깁니다. 비용 `999,999`는 `1000.00A`가 아니라 `1.00B`입니다.
- `1.15 × 100 = 114.999…` 같은 오차를 막기 위해 버림은 `floor(v + 1e-9)`, 올림은 `ceil(v - 1e-9)`로 계산합니다.

### 4.7 `worlds.json`

| 키 | 타입 | 설명 |
|---|---|---|
| `worlds` | array | 순서가 월드 번호 |
| `worlds[].id` | string | 월드 ID |
| `worlds[].displayName` | string | 화면 표시 이름 |
| `worlds[].maps` | array | 정확히 10개. 순서가 스테이지 번호(X)이며, 항목은 `id`(string)와 `displayName`(string) |

- 배경 리소스는 맵 `id`로 찾습니다.
- 준비된 월드를 모두 깨면 마지막 월드의 맵을 계속 사용하고, 몬스터는 계속 강해집니다.

```json
{
  "schemaVersion": 1,
  "worlds": [
    {
      "id": "LibraryGrounds",
      "displayName": "서고 일대",
      "maps": [
        { "id": "LibraryHallway", "displayName": "서고 복도" }
      ]
    }
  ]
}
```

(예시는 맵 1개만 표시했습니다.)

## 5. 강화 비용 계산

- `n`레벨 비용 = `baseCost × r^L × (r^n - 1) / (r - 1)`
- MAX 레벨 수 = `⌊log_r(보유엽전 × (r - 1) / (baseCost × r^L) + 1)⌋`, 남은 레벨로 제한
- 부동소수점 오차 보정은 반복문 없이 최대 1회만 합니다. 계산한 `n`의 비용이 보유 엽전보다 크면 `n - 1`, `n + 1`도 살 수 있으면 `n + 1`을 씁니다.
- x10, x100, x1000은 남은 레벨이 부족하면 남은 만큼만 대상으로 합니다.
- 올림은 표시에만 적용하고, 실제로는 올림하지 않은 비용을 차감합니다.

## 6. 세이브 포맷

| 키 | 타입 | 설명 |
|---|---|---|
| `saveVersion` | int | 세이브 형식 버전 |
| `challengeRoundIndex` | int | 도전 중인 누적 라운드 번호 `S` |
| `isFarming` | bool | 패배 후 직전 라운드를 반복 중인지 여부 |
| `gold` | BigNumber | 보유 엽전 |
| `unlockedSlotCount` | int | 열린 보드 칸 수 |
| `craftLevel` | int | 부적 제작레벨 (1부터) |
| `statLevels` | array | `id`(string), `level`(int) |
| `board` | array | `slot`(int, 0부터), `level`(int). 빈칸은 저장하지 않음 |
| `highestTalismanLevel` | int | 지금까지 달성한 최고 부적 레벨 |
| `chargeStack` | int | 현재 충전 스택 |
| `chargeElapsedSeconds` | double | 다음 스택까지 지난 시간 |
| `lastSavedUnixSeconds` | long | 마지막 저장 시각 (UTC) |

- 반복 중인 라운드는 `max(1, challengeRoundIndex - 1)`로 구하며 따로 저장하지 않습니다.
- 형식을 바꾸면 `saveVersion`을 올리고 이전 버전 변환을 함께 작성합니다.

## 7. 이벤트 페이로드

| 이벤트 | 페이로드 |
|---|---|
| `GoldChanged` | `BigNumber current` |
| `StatLevelChanged` | `StatId id, int level` |
| `ChargeStackChanged` | `int current, int cap` |
| `TalismanCreated` | `int slot, int level` |
| `TalismanMerged` | `int fromSlot, int toSlot, int newLevel` |
| `TalismansRaised` | `int minimumLevel` |
| `HighestTalismanLevelChanged` | `int level` |
| `RoundStarted` | `int roundIndex, bool isFarming` |
| `EnemyDied` | `EnemyType type, BigNumber gold` |
| `RoundCleared` | `int roundIndex` |
| `PlayerHpChanged` | `BigNumber current, BigNumber max` |
| `PlayerDefeated` | `int roundIndex` |

- 페이로드는 GC를 만들지 않도록 `readonly struct`로 만듭니다.
- 충전 진행 시간은 매 프레임 바뀌므로 이벤트로 보내지 않습니다.

## 8. 검산 기준값

아래 값은 공식 검증용입니다. EditMode 테스트에서 이 입력과 결과를 사용합니다. 허용 오차는 상대 오차 `1e-9`입니다.

| 항목 | 입력 | 결과 |
|---|---|---|
| `LinearMilestone` | base 10, inc 1, 구간 500, 배율 2 / x = 499, 500, 1000 | 509, 1020, 4040 |
| `Exponential` | base 1, 증가율 1.1, x = 5 | 1.61051 |
| 강화 비용 | C 100, r 1.1, L 0, n 3 | 331 |
| 강화 비용 | C 10, r 1.004, L 1000, n 100 | 66437.1879937681 |
| MAX 레벨 수 | C 100, r 1.1, L 0 / 엽전 350, 330.9 | 3, 2 |
| 최종 데미지 | 기본 1020, 부적 1.1^5, 치명타 2 | 3285.4404 |
| 최종 데미지 | 위와 같고 `AttackAmp` 0.5 | 4928.1606 |
| 발사 수 | 더블샷 0.3, 트리플샷 0.15 | 1발 59.5%, 2발 25.5%, 3발 10.5%, 4발 4.5%, 평균 1.6발 |
| 몬스터 체력 | 4.4 샘플, S = 5, 중간보스 | 1464.1 |
| 몬스터 체력 | 4.4 샘플, S = 11, 엘리트 | 1167.184107045 |
| 몬스터 체력 | 4.4 샘플, S = 501, 잡몹 | 1.4700713544e+34 |
| 라운드 변환 | S = 1, 10, 11, 101 | 쉬움 1단계 `1-1`, `1-10`, `2-1`, 쉬움 2단계 `1-1` |
| 라운드 변환 | S = 501, 2001, 3001, 4000 | 보통 1단계 `1-1`, 지옥 1단계 `1-1`, 고행 1단계 `1-1`, 고행 10단계 `10-10` |
| 라운드 변환 | S = 4001 | 월드 2 쉬움 1단계 `1-1`, 난이도 순번 6 |
| 표기 (버림) | 999, 1000, 12598, 1e78, 1e81 | `999`, `1.00A`, `12.59A`, `1.00Z`, `1.00AA` |
| 표기 (올림) | 12500.2, 999999 | `12.51A`, `1.00B` |

## 9. 코드 구조

### 9.1 폴더와 어셈블리

| 폴더 (`Assets/_Project/` 하위) | 어셈블리 | 내용 | 참조 |
|---|---|---|---|
| `Scripts/Core/` | `Game.Core` | 공식, `BigNumber`, 보드·전투·성장 규칙. 순수 C#, UnityEngine 참조 금지 (`noEngineReferences`) | 없음 |
| `Scripts/Data/` | `Game.Data` | JSON 로드와 검증, 세이브 입출력 | Core |
| `Scripts/Gameplay/` | `Game.Gameplay` | 진입점, 화면 속 몬스터·투사체, 풀 | Core, Data |
| `Scripts/UI/` | `Game.UI` | uGUI 표시와 입력 전달 | Core, Gameplay |
| `Tests/EditMode/` | `Game.Tests.EditMode` | 단위 테스트 | Core, Data |
| `Data/` | - | 밸런스 JSON | - |

규칙을 `Game.Core`에 모으는 이유는 Unity를 실행하지 않고도 계산과 진행을 테스트하기 위해서입니다.

### 9.2 클래스 책임

**Core**

| 클래스 | 책임 |
|---|---|
| `BigNumber` | 큰 수 연산과 비교 (`readonly struct`) |
| `CurveEvaluator` | 3.2 `Curve` 계산 |
| `UpgradeCostCalculator` | 5장 비용과 MAX 레벨 수 |
| `RoundAddress` | 누적 라운드 번호 ↔ 월드·난이도·단계·스테이지·라운드 변환 |
| `StageScalingTable` | 3.3 `StageScaling` 계산. 난이도 구간 누적합을 생성자에서 만듦 |
| `ModifierSet` | % 증폭 합산. 같은 ID는 더하고 다른 ID는 곱함 |
| `DamageCalculator` | 최종 데미지. **데미지 공식이 있는 유일한 곳** |
| `ShotRoller` | 발사 수 판정 |
| `NumberFormatter` | 4.6 숫자 표기 |
| `Wallet` | 엽전 보유·획득·차감 |
| `StatService` | 능력치 레벨, 강화 구매, 현재 값 조회 |
| `TalismanBoard` | 보드 칸, 제작, 합성, 낮은 부적 올리기, 최고 레벨 |
| `ChargeTimer` | 충전 스택과 진행 시간 |
| `BattleSimulation` | 라운드 1개의 몬스터, 사서 체력, 공격, 승패 |
| `GameFlow` | 9.4 상태 머신. 라운드 진행과 반복 |
| `EventBus` | 7장 이벤트 전달 |
| `IRandom` | 난수 인터페이스. 테스트에서는 정해진 값을 넣음 |

**Data**

| 클래스 | 책임 |
|---|---|
| `GameDataLoader` | JSON 7개를 읽어 불변 데이터 객체로 변환 |
| `GameDataValidator` | 필수 키, 확률 상한, `costGrowthRate > 1`, 충전 시간 > 0, 맵 10개 등을 검사. 오류는 파일과 키 이름을 포함 |
| `SaveRepository` | 세이브 읽기·쓰기·버전 변환 |

**Gameplay**

| 클래스 | 책임 |
|---|---|
| `GameBootstrap` | 유일한 진입점. 객체를 만들어 연결하고 매 프레임 `GameFlow.Tick(deltaTime)` 호출 |
| `BattlePresenter` | `BattleSimulation`의 몬스터 위치를 화면 오브젝트에 반영 |
| `EnemyView`, `ProjectileView`, `DamageTextView` | 표시만 담당. 모두 풀 사용 |
| `BattlePools` | `UnityEngine.Pool.ObjectPool<T>` 보관 |
| `MapBackground` | 맵 ID에 맞는 배경으로 교체 |

**UI**

| 클래스 | 책임 |
|---|---|
| `BattleHudView` | 현재 라운드, 사서 체력, 엽전, 재도전 버튼 |
| `BoardView`, `TalismanView` | 보드 표시, 드래그 입력 전달 |
| `CraftButtonView` | 충전 스택과 진행도, 제작 입력 전달 |
| `StatPanelView`, `StatRowView` | 능력치 목록, 강화 배수, 꾹 누르기 |
| `TabBarView` | 하단 화면 전환. M1에 없는 탭은 잠금 표시 |

### 9.3 의존성 규칙

- `GameBootstrap`이 생성자로 필요한 객체를 넘깁니다. 싱글톤과 가변 `static`은 쓰지 않습니다. 도메인 리로드를 꺼도 상태가 남지 않습니다.
- `EventBus`도 `static`이 아닌 일반 객체이며 `GameBootstrap`이 하나를 만들어 전달합니다.
- 상태 변화는 이벤트로 알리고, UI의 요청은 해당 서비스의 메서드를 호출합니다. UI는 결과를 계산하지 않습니다.
- `Update()`는 `GameBootstrap`과 `BattlePresenter`에만 둡니다. 충전 진행도와 꾹 누르기처럼 매 프레임 갱신이 필요한 UI는 예외입니다.
- 이벤트는 구독한 쪽이 `OnDisable` 또는 `Dispose`에서 해제합니다.

### 9.4 상태 머신 (`GameFlow`)

| 상태 | 들어올 때 | 다음 상태 |
|---|---|---|
| `RoundStarting` | 사서 체력 전부 회복, 몬스터 목록 생성, `RoundStarted` 발행 | 전환 연출이 끝나면 `Fighting` |
| `Fighting` | 매 프레임 `BattleSimulation.Tick` | 마지막 적 처치 → `RoundCleared`, 체력 0 → `Defeated` |
| `RoundCleared` | 남은 잡몹 제거(엽전 없음), 진행도 갱신, `RoundCleared` 발행 | `RoundStarting` |
| `Defeated` | 남은 몬스터 제거, `PlayerDefeated` 발행 | `RoundStarting` |

진행도 갱신 규칙 (`C` = `challengeRoundIndex`):

| 상황 | 처리 |
|---|---|
| 도전 라운드 클리어 | `C`를 1 올리고 계속 도전 |
| 도전 라운드 패배 | `isFarming = true`, `max(1, C - 1)` 라운드 시작 |
| 반복 라운드 클리어 | 같은 반복 라운드를 다시 시작 |
| 반복 라운드 패배 `[임시]` | 같은 반복 라운드를 다시 시작 |
| 재도전 버튼 | 진행 중인 라운드를 즉시 끝내고 `isFarming = false`, `C` 라운드 시작 |

- 같은 프레임에 마지막 적 처치와 사서 체력 0이 겹치면 클리어로 처리합니다.

### 9.5 전투 규칙 (`BattleSimulation`)

- 사서는 거리 0, 몬스터는 `enemySpawnDistance`에서 등장해 `moveSpeed`로 다가옵니다. 위치는 1차원 거리로만 계산합니다.
- 잡몹은 라운드 시작 시점부터 `spawnIntervalSeconds` 간격으로, 마지막 적은 `finalEnemySpawnDelaySeconds`에 등장합니다.
- 몬스터는 거리 0에 닿으면 즉시 한 번 공격하고, 이후 `attackIntervalSeconds`마다 공격합니다.
- 사서는 `baseAttackIntervalSeconds ÷ AttackSpeed`마다 **가장 가까운 적**을 공격합니다 `[임시]`. 거리가 같으면 먼저 등장한 적이 우선입니다.
- 한 번의 공격에서 나온 투사체는 모두 같은 적을 향하고, 빗나가지 않습니다 `[임시]`. 도착 전에 대상이 죽으면 그 투사체는 사라집니다.
- 피해는 투사체가 도착했을 때 적용하고, 데미지 값은 발사할 때 정합니다.
- 초당 회복은 `최대 체력 × HpRegenRate × deltaTime`이며 최대 체력을 넘지 않습니다.
- 최대 체력을 강화하면 늘어난 만큼 현재 체력도 늘립니다 `[임시]`.
- 공격 속도가 빨라도 한 프레임에 밀린 공격을 모두 처리합니다. 프레임률에 따라 결과가 달라지지 않도록 `Tick`은 0.05초 이하로 나누어 계산합니다.

### 9.6 부적 보드 규칙 (`TalismanBoard`)

- 제작: 스택 1개와 빈칸이 필요합니다. 번호가 가장 작은 빈칸에 현재 제작레벨의 부적을 놓습니다.
- 드래그한 칸에 같은 레벨 부적이 있으면 합성, 빈칸이면 이동, 다른 레벨이면 서로 자리를 바꿉니다 `[임시]`.
- 합성 결과는 놓은 칸에 생기고, 원래 칸은 비웁니다.
- 제작하거나 합성하거나 낮은 부적을 올릴 때마다 최고 레벨을 확인하고, 갱신되면 이벤트를 발행합니다.
- 보드가 가득 차고 합성할 짝이 없는 상태는 칸을 더 열거나 제작레벨이 오르면 풀립니다.

### 9.7 세이브

- 저장 시점: 30초마다, 앱이 백그라운드로 갈 때, 종료할 때
- 임시 파일에 먼저 쓴 뒤 교체하고, 직전 파일을 백업으로 1개 보관합니다.
- 본 파일을 읽지 못하면 백업을, 백업도 실패하면 새 게임을 시작하고 로그를 남깁니다. 읽지 못한 파일은 지우지 않습니다.
- M1에서는 앱을 끈 동안 전투와 충전을 진행하지 않습니다. 오프라인 보상 공식이 확정되면 추가합니다.

### 9.8 씬 구성

씬은 `Assets/_Project/Scenes/Main.unity` 하나입니다.

```
Main
├─ GameBootstrap
├─ Main Camera
├─ Battle            (상단 약 1/3)
│  ├─ MapBackground
│  ├─ Librarian
│  └─ PoolRoot
├─ Canvas            (1080x1920 기준, Safe Area 적용)
│  ├─ BattleHud
│  ├─ BottomArea
│  │  ├─ BoardPanel  (BoardView, CraftButtonView)
│  │  └─ StatPanel
│  └─ TabBar
└─ EventSystem
```

M1은 단색 도형과 임시 그림으로 만듭니다. 정식 그림은 M1 검수 후 교체합니다.
