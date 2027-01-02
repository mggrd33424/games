# ARCHITECTURE.md — 데이터 스키마와 구조

> **상태:** M1 데이터 스키마 v1 확정. 상태 머신·클래스 설계는 M1 수치가 채워진 뒤 추가합니다 (`WORKFLOW.md` 4번 순서).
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
| `DoubleShotChance` | Quick | 더블샷 확률 |
| `TripleShotChance` | Quick | 트리플샷 확률 |
| `TalismanCraftLevel` | Talisman | 부적 제작레벨 (1 이상 정수) |
| `BoardSlotCount` | Talisman | 보드 칸 수 (정수) |
| `ChargeStackCap` | Talisman | 충전 스택 상한 (정수) |
| `ChargeTimeSeconds` | Talisman | 스택 1개 충전 시간. `increment`는 음수이며 최대 레벨에서도 0보다 커야 함 |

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

```json
{
  "schemaVersion": 1,
  "powerCurve": { "type": "Exponential", "baseValue": 1.0, "growthRate": 1.1 },
  "visualCycleLength": 24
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
      "tierCount": 5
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
| 몬스터 체력 | 4.4 샘플, S = 5, 중간보스 | 1464.1 |
| 몬스터 체력 | 4.4 샘플, S = 11, 엘리트 | 1167.184107045 |
| 몬스터 체력 | 4.4 샘플, S = 501, 잡몹 | 1.4700713544e+34 |
| 라운드 변환 | S = 1, 10, 11, 101 | 쉬움 1단계 `1-1`, `1-10`, `2-1`, 쉬움 2단계 `1-1` |
| 라운드 변환 | S = 501, 2501, 3500 | 보통 1단계 `1-1`, 고행 1단계 `1-1`, 고행 10단계 `10-10` |
| 라운드 변환 | S = 3501 | 월드 2 쉬움 1단계 `1-1`, 난이도 순번 6 |
| 표기 (버림) | 999, 1000, 12598, 1e78, 1e81 | `999`, `1.00A`, `12.59A`, `1.00Z`, `1.00AA` |
| 표기 (올림) | 12500.2, 999999 | `12.51A`, `1.00B` |
