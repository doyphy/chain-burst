# ChainBurst

> **Unreal Engine 5.8 · C++ · GAS** 기반 멀티플레이어 협동(PvE) 3인칭 액션 게임  
> 1인 개발로 기획부터 완성까지 진행했고, 이 문서는 **왜 그렇게 설계했고 왜 바꿨는지**를 중심으로 정리했습니다.

![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.8-0E1128?logo=unrealengine)
![Language](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus)
![GAS](https://img.shields.io/badge/GameplayAbilitySystem-사용-5A2D82)
![Network](https://img.shields.io/badge/Network-Listen%20Server%20·%20EOS%20P2P%20%2F%20LAN-2E7D32)

---

## 🎮 게임 다운로드

[![게임 다운로드](https://img.shields.io/badge/게임_다운로드-Windows_·_1.8GB-FF0000?style=for-the-badge&logo=github&logoColor=white&labelColor=111111)](https://github.com/doyphy/chain-burst/releases/latest)

설치 없이 압축을 풀어 바로 실행할 수 있고, 혼자서도 플레이할 수 있습니다. 조작법과 접속 방법은 다운로드 페이지에 있습니다.

---

## 💻 C++ 소스 코드

[![C++ 소스 코드](https://img.shields.io/badge/C%2B%2B-소스_코드_폴더_열기-00599C?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=111111)](Source/ChainBurst)

캐릭터와 어빌리티처럼 게임의 중심이 되는 클래스부터 보시는 것을 추천합니다. 맨 아래 [주요 클래스 소스 코드](#main-classes)에 역할별로 정리했습니다. 사례에 있는 `C++ 코드` 버튼을 누르면 해당 코드가 바로 열립니다.

---

## 📒 개발 문서 (노션)

[![Notion](https://img.shields.io/badge/Notion-Project_CB_개발_문서-000000?style=for-the-badge&logo=notion&logoColor=white)](https://sprout-whitefish-298.notion.site/project-cb?source=copy_link)

기능을 구현하며 고민한 과정과 디버깅 기록의 원문입니다. 아래 사례에 있는 `디버깅 기록` 버튼도 이 문서의 해당 글로 연결됩니다.

---

## 🎬 데모 영상

[![Watch the video](https://img.youtube.com/vi/4FiAOKTMSoU/maxresdefault.jpg)](https://youtu.be/4FiAOKTMSoU)

---

## 📌 개발 과정에서 생긴 주요 문제 요약

개발하면서 겪은 문제 중 8건을 골랐습니다. 그 밖의 문제는 맨 아래 **더 보기**와 노션 개발 문서에 정리했습니다.

| 문제 (누르면 해당 사례로 이동) | 해결 |
|---|---|
| 1. [스킬이 늘수록 상속만으로는 세부 조정이 어려움](#case-1) | 공격 기능을 떼어내 필요한 어빌리티가 조립 |
| 2. [빠른 공격이 적을 통과하고, 빗나간 공격이 맞음](#case-2) | 칼날이 지나간 공간을 검사하고, 판정은 세로로만 넓힘 |
| 3. [서버에서만 판정하면 내 화면에서 벤 공격이 빗나감](#case-3) | 로컬에서 감지하고 서버에서 검증 |
| 4. [공격을 중간에 끊으면 위치가 되돌아감](#case-4) | 재생과 정지를 같은 경로로 통일 |
| 5. [다른 플레이어의 화면에서 무기 자세가 0.5초 늦음](#case-5) | 복제 주기가 원인임을 찾아 **500~517ms → 36ms** |
| 6. [2배속 공격의 후반부가 판정되지 않음](#case-6) | 블렌드 시간도 재생 속도에 맞춰 조정 |
| 7. [닫힌 방이 LAN 목록에 계속 남음](#case-7) | 엔진 소스에서 원인을 찾아, 엔진 수정 없이 해결 |
| 8. [보스가 처음 등장할 때 화면이 멈춤](#case-8) | PSO 생성이 원인. 실제 게임에서 다시 재고 **고치지 않기로 결정** |

---

## 🔎 프로젝트 개요

| 항목 | 내용 |
|---|---|
| **개발 기간 · 인원** | 2026.03 ~ 2026.10 · 1인 개발 |
| **직접 한 일** | 기획, 아키텍처 설계, C++ 구현 전체 (3D 모델과 애니메이션은 마켓플레이스 에셋 사용) |
| **C++ / 블루프린트** | 게임 규칙·판정·네트워크는 C++, 데이터 설정·연출·비헤이비어 트리 구성은 블루프린트 |
| **네트워크** | 리슨 서버, 서버 권위. 한 빌드에서 온라인(EOS P2P)과 LAN을 골라 접속 |
| **엔진 · 주요 기능** | Unreal Engine 5.8 (5.5부터 차례로 업그레이드) · GAS, Motion Warping, Enhanced Input, Online Services, Behavior Tree/EQS, Niagara |
| **게임 흐름** | 로비 → 웨이브 사냥과 공유 레벨업 → 보스전 → 클리어 |

📁 코드와 설계 문서는 공개되어 있습니다. 마켓플레이스 에셋은 비공개 저장소에 있어, 프로젝트를 받아도 맵과 캐릭터가 정상적으로 열리지 않습니다. 플레이는 위의 **게임 다운로드**를 이용해 주세요.

### 설계할 때 지킨 네 가지 기준

1. **어느 머신에서 도는지 이름에 드러내기**: 모든 기능은 멀티플레이를 전제로 만들고, 서버 전용 함수는 `Auth_`, 로컬 전용 함수는 `Local_`을 붙였습니다.
2. **캐릭터의 차이는 데이터로**: 메시, 어빌리티, 무기, 입력, UI는 코드에서 나누지 않고 데이터 에셋(`Loadout`) 하나로 넣습니다.
3. **상속보다 조합**: 상속은 발동 방식이나 소유 구조가 다를 때만 쓰고, 함께 쓰는 기능은 조각(`Fragment`)이나 컴포넌트로 뺍니다. ([1번 사례](#case-1))
4. **구현 전에 덜어내기**: 중복된 값, 도달할 수 없는 방어 코드, 화면에서 차이가 보이지 않는 설정은 [설계 검토](Docs/Tech/Conventions/DesignReview.md)에서 먼저 걷어냅니다.

---

## 🧭 개발 과정: 고민과 해결

구조를 바꾼 이유, 기술을 고른 이유, 최적화와 트러블슈팅을 사례별로 정리했습니다. 문제가 생기면 엔진 소스를 따라가 원인을 확인했고, 엔진 코드는 수정하지 않고 프로젝트 코드에서 해결했습니다.

<a id="case-1"></a>

### 1. 상속만으로 확장하다가 생긴 문제점

[![설계 문서: ActionFragment.md](https://img.shields.io/badge/설계_문서-ActionFragment.md-6B7280?style=for-the-badge&logo=markdown&logoColor=white&labelColor=111111)](Docs/Tech/Gameplay/ActionFragment.md)
[![C++ 코드: 공격 조각 조립](https://img.shields.io/badge/C%2B%2B_코드-공격_조각_조립-111111?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=00599C)](https://github.com/doyphy/chain-burst/blob/v0.24.3/Source/ChainBurst/Private/AbilitySystem/Abilities/Combat/CBAIAttackAbility.cpp#L66-L77)

**처음 설계: 공통 기능을 묶고 상속으로 확장**

<img src="Docs/img/Ability/초기어빌리티계층.png" width="750">

처음에는 어빌리티의 공통 기능(헬퍼, 조건 검사, 몽타주 등)을 베이스에 두고, 발동 방식(입력 / 이벤트 / AI) 따라 상속받는 방식으로 확장했습니다.

설계하고 나누고 추가하느라 번거로운 작업이 종종 있었지만 역할이 분명했고, 기반이 잡힌 뒤로는 편했습니다. 플레이어/AI/대시/피격/사망 어빌리티 등 목적에 맞는 클래스를 상속하고 필요한 부분만 채우면 됐습니다.

**한계: 스킬을 세세하게 바꾸기 어려움**

* **기능과 계층의 기준이 달랐습니다.** 계층은 "어떻게 발동하는가"로 나뉘는데, 무기 트레이스는 플레이어와 AI 공격에 모두 필요했습니다. 부모가 서로 달라 같은 트레이스·데미지 코드를 양쪽에 두었습니다. 여러 명을 동시에 때리면 데미지가 `N²`번 들어가던 버그도 두 클래스에서 똑같이 고쳐야 했습니다.

* **기능이 늘수록 번거로워지는 구조였습니다.** 범위 공격과 투사체를 넣으려면 그에 맞는 클래스를 또 상속하거나 기존 클래스에 계속 덧붙여야 했습니다. 근접과 투사체를 함께 쓰는 스킬은 어느 쪽을 상속할지부터 애매했습니다.

**고민: 여러 클래스가 함께 쓰는 기능을 어떻게 분리할까**

부모에 두는 방법과, 기능을 별도 객체로 떼어내는 방법을 비교했습니다.

| 검토한 방법 | 판단 |
|---|---|
| 공통 부모로 올리기 | 대시·피격·사망처럼 무기와 무관한 어빌리티까지 공격 코드를 갖게 됨 |
| "무기 공격" 부모를 중간에 추가 | 입력 / AI로 나눈 기준과 충돌하고 계층만 깊어짐 |
| 부모가 조각 배열을 들고 차례로 호출 | 조각끼리 연결하느라 부모가 다시 "히트"를 알게 되고, 코드만 읽어서는 무엇이 언제 실행되는지 보이지 않음 |
| **어빌리티가 필요한 조각을 직접 소유하고 호출** | 부모는 기능을 몰라도 되고, 실행 순서가 코드에 그대로 보임 → **선택** |

**바꾼 구조: 발동 방식은 상속으로, 공격 기능은 조합으로**

<img src="Docs/img/Ability/어빌리티기능조각구조.png" width="750">

상속이 잘 맞던 발동 방식은 그대로 두고, 공격 기능만 WeaponTrace / AreaAttack / Projectile 조각으로 떼어내 어빌리티가 멤버로 소유하게 했습니다.

```cpp
// AI 공격 어빌리티
PlayActionMontage();     
WeaponTrace->Start();                      // 근접 공격 기능 (이벤트를 받으면 동작)
AreaAttack->Start();                       // 범위 공격 기능 (이벤트를 받으면 동작)
Projectile->Start(GetBlackboardTarget());  // 투사체 공격 기능 (이벤트를 받으면 동작)
```

**개선 효과**

| | 이전 | 이후 |
|---|---|---|
| 공통 기능 수정 | 플레이어와 AI 공격을 각각 수정 | 조각 하나만 수정 |
| 새 공격 기능 추가 | 클래스를 상속하거나 기존 클래스에 덧붙임 | 조각을 만들고 필요한 어빌리티에 연결. 이후 범위 공격과 투사체를 이렇게 추가했고, 플레이어 공격 코드는 고치지 않음 |
| 새 스킬 제작 | 기능 조합이 달라지면 C++ 클래스부터 고민 | 몽타주의 노티파이 배치와 BP 값으로 조합. 보스의 모든 공격과 일반 적의 공격이 같은 C++ 클래스를 사용 |

> 💡 **배운 점**<br>
> 발동 방식처럼 잘 바뀌지 않는 기준에는 상속이, 스킬마다 달라지는 기능에는 조립이 맞습니다.

---

<a id="case-2"></a>

### 2. 빠른 공격이 적을 통과하고, 빗나간 공격이 맞던 문제

[![디버깅 기록: 빠른 공격 통과](https://img.shields.io/badge/디버깅_기록-빠른_공격_통과-111111?style=for-the-badge&logo=notion&logoColor=white&labelColor=FF0000)](https://sprout-whitefish-298.notion.site/v1-2_-3792a74e9c6f807e97a3e9c42c4720f2?pvs=143)
[![디버깅 기록: 키 작은 적 판정](https://img.shields.io/badge/디버깅_기록-키_작은_적_판정-111111?style=for-the-badge&logo=notion&logoColor=white&labelColor=FF0000)](https://sprout-whitefish-298.notion.site/v2-2-3e22a74e9c6f80ffa937e07434acb614)
[![설계 문서: Combat.md](https://img.shields.io/badge/설계_문서-Combat.md-6B7280?style=for-the-badge&logo=markdown&logoColor=white&labelColor=111111)](Docs/Tech/Gameplay/Combat.md)
[![C++ 코드: 무기 판정](https://img.shields.io/badge/C%2B%2B_코드-무기_판정-111111?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=00599C)](https://github.com/doyphy/chain-burst/blob/v0.24.3/Source/ChainBurst/Private/Components/Combat/CBCombatComponent.cpp#L303-L460)

**처음 설계: 매 프레임 칼날을 검사**

공격 몽타주가 정한 구간 동안, 매 프레임 무기의 시작점에서 끝점까지 검사했습니다. 단순한 방법이었지만 개발하면서 맞아야 할 공격이 빗나가거나, 빗나간 공격이 맞는 문제가 차례로 나왔습니다.

<img src="Docs/img/Combat/무기판정개선과정.png" width="750">

**문제마다 고친 과정**

| 문제 | 원인 | 바꾼 방법 |
|---|---|---|
| [빠른 공격이 적을 통과](https://sprout-whitefish-298.notion.site/v1-2_-3792a74e9c6f807e97a3e9c42c4720f2?pvs=143) | 프레임과 프레임 사이에 칼날이 지나간 공간을 검사하지 않음 | 칼날을 여러 점으로 나누고, 각 점의 **지난 위치에서 이번 위치까지** 훑음. 공격 구간이 끝날 때 남은 부분도 한 번 더 검사 |
| 빗나간 공격이 맞음 | 이동용 캡슐로 판정했는데, 캡슐이 몸보다 넓음 | 판정 전용 충돌 채널을 만들고 몸 모양(피직스 바디)으로 판정 |
| [키 작은 적이 맞지 않음](https://sprout-whitefish-298.notion.site/v2-2-3e22a74e9c6f80ffa937e07434acb614) | 칼날이 적의 머리 위로 지나감 | 판정을 세로로만 넓힘 |
| 벽 너머의 적이 맞음 | 칼날이 처음부터 벽을 뚫고 있으면, 훑는 경로가 벽에 걸리지 않음 | 공격자와 대상의 중심 사이가 벽에 막히면 제외 |

<img src="Docs/img/Combat/무기판정변화과정.gif" width="750">

**고민: 판정을 어떻게 넓힐까**

키 작은 적을 맞히려면 판정을 넓혀야 했습니다. 하지만 그냥 넓히면 바로 앞에서 고친 "빗나간 공격이 맞는 문제"가 되살아납니다.

| 검토한 방법 | 판단 |
|---|---|
| 판정 반지름 키우기 | 모든 방향으로 넓어져 빗나간 공격이 다시 맞음 |
| [세로 높이를 고정 값으로 지정](https://sprout-whitefish-298.notion.site/v2-2-3e22a74e9c6f80ffa937e07434acb614) | 캐릭터마다 맞는 값이 달라 계속 조정해야 함 |
| [**공격자의 몸 높이만큼 세로로만 넓히기**](https://sprout-whitefish-298.notion.site/v2-2-3e22a74e9c6f80ffa937e07434acb614) | 가로 오차는 눈에 바로 보이지만 세로 오차는 거의 보이지 않음. 높이를 공격자의 캡슐에서 가져오므로 캐릭터마다 맞출 값도 없음 → **선택** |

```cpp
// 칼날을 나눈 점마다 실행 (간추린 코드)
FVector PrevPoint = FMath::Lerp(PrevRootLocs[w], PrevTipLocs[w], Alpha);  // 지난 프레임의 위치
FVector CurrPoint = FMath::Lerp(CurrRootLoc, CurrTipLoc, Alpha);          // 이번 프레임의 위치

// 가로(XY)는 칼날을 그대로 따라가고, 세로(Z)만 공격자의 발끝 ~ 머리끝까지 넓힘
const FVector TraceStart(PrevPoint.X, PrevPoint.Y, BandCenterZ);
const FVector TraceEnd(CurrPoint.X, CurrPoint.Y, BandCenterZ);
CapsuleTraceMulti(TraceStart, TraceEnd, TraceRadius, BandHalfHeight, ...);
```

**감수한 것**: 세로로 넓힌 만큼 내려베기의 사거리가 늘어나고, 계단이나 턱에 판정이 걸릴 수 있습니다.

> 💡 **배운 점**<br>
> 너무 정확하게 검사하면 맞히기 어려워 타격감이 없고, 너무 느슨하게 검사하면 빗나가도 맞습니다. 정확한 판정과 불편하지 않은 타격감 사이에서 고민을 많이 했고, 눈에 잘 띄는 가로는 정확하게, 잘 보이지 않는 세로는 너그럽게 잡았습니다. 단순해 보이는 공격에도 타협이 필요하고, 전부 다 챙길 수는 없습니다.

---

<a id="case-3"></a>

### 3. 서버에서만 히트를 판정할 때 생기는 문제

[![설계 문서: Combat.md](https://img.shields.io/badge/설계_문서-Combat.md-6B7280?style=for-the-badge&logo=markdown&logoColor=white&labelColor=111111)](Docs/Tech/Gameplay/Combat.md)
[![C++ 코드: 서버 검증](https://img.shields.io/badge/C%2B%2B_코드-서버_검증-111111?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=00599C)](https://github.com/doyphy/chain-burst/blob/v0.24.3/Source/ChainBurst/Private/Components/Combat/CBCombatComponent.cpp#L716-L791)

**고민: 히트를 서버에서 감지할까, 로컬에서 감지할까**

무기 판정을 처음 설계할 때 가장 오래 고민한 부분입니다. 가장 일반적인 방법은 서버에서 감지하는 것입니다. PvP 같은 경쟁 게임이나 정확한 판정이 필요한 게임이라면 이 방법이 맞습니다.

하지만 두 가지가 걱정됐습니다.

* **타격감**: 서버에는 제 공격이 지연만큼 늦게 도착하고, 그 사이에도 적은 움직입니다. 내 화면에서 분명히 벤 공격이 서버에서는 빗나갈 수 있습니다.
* **호스트의 부담**: 이 게임은 플레이어 한 명이 서버를 겸하는 리슨 서버 방식입니다. 호스트는 자기 게임을 하면서 서버 역할과 AI까지 맡는데, 모든 플레이어의 무기 판정까지 맡기고 싶지 않았습니다.

<img src="Docs/img/Combat/히트감지위치비교.png" width="750">

| 검토한 방법 | 판단 |
|---|---|
| 서버에서 감지 | 가장 안전하고 공정하지만, 지연이 있으면 화면에서 벤 공격이 빗나가고 판정이 모두 호스트에 몰림 |
| 로컬에서 감지하고 결과를 그대로 적용 | 타격감이 좋고 부담도 나뉘지만, 조작된 클라이언트가 아군이나 멀리 있는 적을 맞았다고 보내도 막을 수 없음 |
| **로컬에서 감지하고 서버에서 간단히 검증** | 보이는 대로 맞고 부담도 나뉘면서, 말이 안 되는 히트는 서버가 거름 → **선택** |

만들려는 게임은 플레이어끼리 겨루지 않는 협동 게임이라, 엄격한 정확함이나 공정성은 크게 중요하지 않았습니다. 그래서 **타격감을 살리면서 호스트의 부담도 나눌 수 있는** 로컬 감지를 골랐습니다.

**정한 구조: 감지는 로컬, 검증과 데미지는 서버**

<img src="Docs/img/Combat/히트검증과데미지.png" width="750">

클라이언트는 데미지가 아니라 "누가 어디를 맞았는지"만 보냅니다. 서버는 **적대 진영인지**, **서버가 아는 위치로도 닿을 만한 거리인지**를 검사하고, 데미지는 서버가 직접 계산해 적용합니다. 플레이어의 무기 판정은 각자의 PC가 나눠 처리하고, 호스트에는 AI의 공격 판정과 간단한 검증만 남습니다. (줄어든 부담을 따로 측정하지는 않았습니다.)

```cpp
// [서버] 클라이언트가 보낸 히트를 하나씩 검증 (간추린 코드)
// 허용 거리 = 무기 끝까지의 거리 + 판정 범위 + 지연 보정값
const float AllowedDistance = AttackerToTipDistance + TraceExtent + HitValidationTolerance;

if (!IsHostileTarget(HitActor)) continue;        // 적이 아니면 버림
if (ActualDistance > AllowedDistance) continue;  // 너무 멀면 버림

ValidatedHandle.Add(new FGameplayAbilityTargetData_SingleTargetHit(*HitResult));
```

**감수한 것**

* **데미지와 피격 효과는 서버 검증이 끝난 뒤에 나옵니다.** 맞고 빗나가는 결과는 화면과 같아졌지만, 효과가 나오는 시점까지 앞당긴 것은 아닙니다.
* **벽 너머 공격은 로컬에서만 막습니다.** 서버가 지연된 위치로 벽을 다시 재면 기둥 근처의 정당한 공격까지 거부될 수 있어 넣지 않았습니다.
* **맞은 지점 같은 정보는 클라이언트 값을 그대로 씁니다.** 경쟁 게임으로 바꾼다면 서버 검증을 강화해야 합니다.

> 💡 **배운 점**<br>
> 멀티플레이에서는 모든 것을 다 챙길 수 없었습니다. 제약이 많아 원하는 대로 구현할 수 있는 경우가 드물었고, 정확함과 타격감, 서버의 부담 사이에서 늘 타협해야 했습니다. 알맞은 방법도 리슨 서버인지 데디케이티드 서버인지, 경쟁 게임인지 협동 게임인지에 따라 달랐습니다. 그래서 개발을 시작할 때 **어떤 멀티플레이 환경에서 돌아갈 게임인지부터 확실히 정하는 것**이 중요하다고 느꼈습니다.

---

<a id="case-4"></a>

### 4. 몽타주를 모든 화면에서 똑같이 재생하기 어려웠던 문제

[![디버깅 기록: 전체 과정 보기](https://img.shields.io/badge/디버깅_기록-전체_과정_보기-111111?style=for-the-badge&logo=notion&logoColor=white&labelColor=FF0000)](https://sprout-whitefish-298.notion.site/3c42a74e9c6f80dabefefbf3b84ab0fa?pvs=143)
[![설계 문서: Montage.md](https://img.shields.io/badge/설계_문서-Montage.md-6B7280?style=for-the-badge&logo=markdown&logoColor=white&labelColor=111111)](Docs/Tech/Gameplay/Montage.md)
[![C++ 코드: 몽타주 재생 큐](https://img.shields.io/badge/C%2B%2B_코드-몽타주_재생_큐-111111?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=00599C)](https://github.com/doyphy/chain-burst/blob/v0.24.3/Source/ChainBurst/Private/GameplayCues/CBGCN_PlayAction.cpp#L10-L61)

**처음 선택: 편한 기본 기능 대신 `GameplayCue`**

공격 모션(몽타주)에는 이동도 들어 있어, 모든 화면에서 똑같이 재생돼야 합니다. 마침 GAS에는 이를 위한 `PlayMontageAndWait`가 있습니다. 몽타주가 끝나거나 끊긴 때를 알려 주고, 다른 화면의 재생 위치도 서버에 맞춰 주는 편한 기능입니다.

그런데 이 함수를 쓰면 내 캐릭터는 자연스러운데 **다른 플레이어의 캐릭터는 끊겨 보였습니다.** 서버의 재생 위치에 맞추는 과정에서 끊긴다고 짐작했지만, **오래 디버깅해도 원인을 찾지 못했습니다.** 결국 자연스러운 움직임을 위해 편한 기능과 자동 동기화를 포기하고, 모든 화면에 재생 신호를 보내는 `GameplayCue`를 골랐습니다.

**문제: 공격을 중간에 끊으면 위치가 되돌아감**

자동 동기화를 포기했으니 직접 맞춰야 했는데, 여기서 문제가 생겼습니다. 후딜레이를 끊는 공격을 쓰면 캐릭터가 버벅이며 위치가 되돌아가고, 다른 플레이어의 화면에서는 몽타주가 끝까지 재생됐습니다.

<img src="Docs/img/Action/공격정지위치보정.gif" width="750">

단서는 **몽타주를 끝까지 재생하면 오차가 없다**는 점이었습니다. 이동량이 애니메이션(루트모션)에서 나오므로, 화면마다 **멈추는 지점**이 다르다는 뜻이었습니다.

확인하려고 끊는 시점을 일부러 앞당겨 보니, 공격한 화면은 바로 멈췄지만 다른 화면에서는 모션이 계속됐습니다.

<img src="Docs/img/Action/공격정지불일치.gif" width="750">

원인은 두 가지였습니다.

<img src="Docs/img/Action/몽타주재생정지동기화.png" width="750">

* **다른 플레이어의 화면에는 몽타주를 멈추는 곳이 없었습니다.** 재생은 모든 화면에 알렸지만, 정지는 어빌리티 안에서 직접 호출했습니다. 그 화면에는 어빌리티가 없어 멈추지 못했습니다.
* **서버도 몽타주를 제때 멈추지 못했습니다.** 클라이언트의 "어빌리티 종료" 신호가 "정지 이벤트"보다 항상 먼저 도착해, 서버의 어빌리티가 몽타주를 멈추기 전에 끝났습니다.

**해결: 재생과 정지를 같은 경로로**

* 재생, 정지, 섹션 점프를 모두 같은 `GameplayCue` 경로로 보냅니다. **재생과 정지가 같은 지연을 겪으므로** 화면마다 거의 같은 지점에서 멈춥니다.
* 어빌리티 종료는 복제하지 않고, 각 머신이 스스로 정리합니다.
* 몽타주 인스턴스 ID로 종료를 확인해, 이전 공격의 늦은 종료 이벤트가 새 공격을 끊지 않게 했습니다.
* 서버가 콤보를 거부하면 화면마다 다른 콤보가 재생돼 이동량이 또 어긋납니다. 진행 직전 상태를 예측 키와 함께 저장해 두고, 거부된 키가 일치할 때만 되돌립니다. 서버는 직전 단계에 머물러 있으므로, 콤보를 처음으로 되돌리면 오히려 계속 어긋납니다.

<img src="Docs/img/Action/공격정지결과.gif" width="750">

**뒤늦게 찾은 `PlayMontageAndWait`의 끊김 원인: 복제 주기**

원인은 전혀 다른 문제를 고치다가 나왔습니다. 무기를 장착하고 해제할 때 다른 화면의 모션이 맞지 않는 문제([5번 사례](#case-5))를 추적하다가, `PlayerState`의 복제 주기가 초당 1번인 것을 알고 30번으로 올렸습니다.

**"설마 그 끊김도 이것 때문이었을까"** 싶어 `PlayMontageAndWait`를 다시 시험했습니다. 패킷 지연과 손실을 걸어도, 그동안 풀지 못했던 끊김이 사라져 있었습니다. 엔진 코드를 따라가 보니 이유는 이랬습니다.

1. 재생 위치를 맞추는 일은 `PlayMontageAndWait`가 아니라 ASC가 합니다. ASC에 담긴 몽타주 정보가 복제되고, 이 복제는 **ASC를 가진 액터의 주기**를 따릅니다.
2. 엔진은 몽타주를 시작할 때 즉시 복제를 요청하지만, 그 대상은 캐릭터입니다. 플레이어의 ASC는 `PlayerState`에 있어, 몽타주 정보는 최대 1초 정도 늦게 도착할 수 있었습니다.
3. 다른 화면은 몽타주를 뒤늦게 시작하고, 서버와 0.1초 넘게 차이 나면 **재생 위치를 한 번에 건너뜁니다.** 앞부분이 빠진 채 중간부터 나오므로 끊겨 보입니다.

우연히 해결된 것은 아닌지 확인하려고, 지금 엔진(5.8)에서 복제 주기를 처음 값으로 되돌리고 공격을 `PlayMontageAndWait`로 재생해 봤습니다.

| `PlayerState` 복제 주기 | 다른 플레이어의 캐릭터 |
|---|---|
| 초당 1번 (처음 선택할 때의 값) | **끊겨 보임** |
| 초당 30번 (주기를 올린 뒤의 시험) | 끊기지 않음 |

처음에 본 끊김이 그대로 재현됐습니다. `PlayMontageAndWait`나 엔진 버전이 아니라 **복제 주기가 원인**이었습니다.

**결정: 그래도 `GameplayCue`를 유지**

끊김이 풀렸으니 `PlayMontageAndWait`로 돌아갈 수도 있었습니다. 하지만 이미 `GameplayCue` 방식으로 구현하고 많이 다듬은 뒤였습니다. **꼭 필요한 전환이 아니라면 잘 동작하는 구조를 그대로 쓰는 것**이 맞다고 판단했습니다.

* 바꾸면 어렵게 맞춘 재생과 정지 동기화를 처음부터 다시 확인해야 합니다.
* 큐 방식의 장점도 있습니다. 기본 기능은 재생하는 동안 위치 정보를 계속 복제하지만, 큐는 액션당 한 번만 보내 AI가 많은 게임에 유리하다고 생각했습니다. (실제 전송량을 따로 측정하지는 않았습니다.)

**감수한 것**: 큐는 비신뢰 전송이라, 유실되면 그 화면에서 모션이 빠집니다. 어떤 문제가 보이면 방식을 다시 검토할지 [설계 문서](Docs/Tech/Gameplay/Montage.md)에 조건으로 남겼습니다.

> 💡 **배운 점**<br>
> 멀티플레이에서 동기화는 정말 까다로웠습니다. 자연스럽게 보이려면 포기해야 하는 것이 많았고, 그 하나하나가 비용이었습니다. 처음에는 편한 기능과 자동 동기화를 포기했고, 나중에 끊김을 없앤 복제 주기도 결국 통신 부담이었습니다. 이 일을 겪으며 **꼭 지연 없이 맞춰야 하는지, 그렇다면 무엇을 포기할지, 아니면 더 덜어내고 최소한의 주기로 맞춰도 되는지**를 고민하게 됐고, 동기화 최적화를 보는 시야도 넓어졌습니다. 자연스러움과 성능을 함께 챙기려면 그만큼 많이 고민하고 타협해야 합니다.

---

<a id="case-5"></a>

### 5. 다른 플레이어의 화면에서 무기 장착/해제 자세만 0.5초 늦던 문제 (`500~517ms → 36ms`)

[![디버깅 기록: 전체 과정 보기](https://img.shields.io/badge/디버깅_기록-전체_과정_보기-111111?style=for-the-badge&logo=notion&logoColor=white&labelColor=FF0000)](https://sprout-whitefish-298.notion.site/3ca2a74e9c6f800c99d7e2ca11afb3b9?pvs=143)
[![설계 문서: Multiplayer.md](https://img.shields.io/badge/설계_문서-Multiplayer.md-6B7280?style=for-the-badge&logo=markdown&logoColor=white&labelColor=111111)](Docs/Tech/Conventions/Multiplayer.md)
[![C++ 코드: 복제 주기 설정](https://img.shields.io/badge/C%2B%2B_코드-복제_주기_설정-111111?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=00599C)](https://github.com/doyphy/chain-burst/blob/v0.24.3/Source/ChainBurst/Private/PlayerState/CBPlayerState.cpp#L13-L19)

**처음 선택: 자세 동기화를 상태 태그에 맡기기**

멀티플레이에서는 모든 화면의 애니메이션이 함께 바뀌어야 합니다. GAS는 상태 태그를 알아서 복제해 주므로, "전투 중" 태그가 바뀌면 각 화면이 서 있는 자세를 바꾸도록 만들었습니다. 동기화 코드를 따로 만들지 않아도 되는 편한 방법이었습니다.

**문제: 무기는 손에 있는데 자세만 늦게 바뀜**

무기를 장착하면 모션이 재생되고, 정한 순간에 무기가 손에 붙으면서 서 있는 자세도 전투 자세로 바뀌어야 합니다. 그런데 다른 플레이어의 화면에서는 모션과 무기는 제때 바뀌는데 **자세만 한 박자 늦었습니다.** 무기를 이미 뽑고도 비전투 자세로 있다가, 모션이 끝난 뒤에야 전투 자세로 바뀌었습니다. 클라이언트에서는 자기 캐릭터의 무기를 해제할 때도 이전 자세로 잠깐 되돌아갔습니다.

<img src="Docs/img/Combat/무기장착자세전환불일치.gif" width="750">

**추적: 고치기 전에 시간부터 재기**

자세를 바꾸는 신호인 태그가 늦게 도착한다고 의심했지만, 애니메이션의 전환 설정이 문제일 수도 있었습니다. 그래서 서버에서 상태를 바꾼 시각과 다른 화면에 태그가 도착한 시각을 로그로 남겨 비교했습니다.

장착할 때는 **517ms**, 해제할 때는 **500ms**가 걸렸습니다. 한 PC에서 창 두 개로 실행해 네트워크 지연이 거의 없는데도 이만큼 늦었습니다. 애니메이션이 아니라 **태그가 전달되는 과정**이 문제였습니다.

**원인: 한 번의 전환이 서로 다른 경로로 전달됨**

<img src="Docs/img/Combat/무기장착자세지연개선.png" width="750">

모션은 RPC로 바로 보내고, 무기는 무기 액터가, 상태 태그는 ASC가 복제합니다. 엔진 코드를 확인해 보니 ASC 같은 컴포넌트는 자기 복제 주기가 없고 **소유 액터의 주기**를 따랐습니다. 플레이어의 ASC를 둔 `PlayerState`는 이름이나 점수처럼 급하지 않은 값을 담는 액터라, 기본 주기가 초당 1번입니다. 보낼 기회가 1초에 한 번뿐이니 평균 0.5초쯤 늦고, 측정값과도 맞았습니다.

**고민: 자세 하나 때문에 ASC 전체의 주기를 올려야 할까**

태그 복제만 따로 빠르게 할 수는 없었습니다. 태그는 ASC와 함께 복제되므로, 주기를 올리면 ASC에 담긴 다른 값의 전송 부담도 함께 늘 수 있습니다. 애니메이션을 부드럽게 맞추려고 그 부담을 져도 되는지 고민하며 두 가지 방법을 비교했습니다.

| 방법 | 장점 | 단점 |
|---|---|---|
| 자세 전환을 RPC로 따로 보내기 | 복제 주기를 기다리지 않음 | 같은 상태를 보내는 길이 둘로 늘고, 자세 전환만 해결됨 |
| **`PlayerState`의 복제 주기 올리기 (선택)** | 가장 적게 고치고, ASC에 담긴 체력 같은 다른 값도 함께 빨라짐 | 전송량이 늘 수 있음 |

**해결: 지금 규모에서는 주기를 올리기**

지금 프로젝트의 규모에서는 문제가 없다고 판단해, 가장 적게 고치는 쪽을 골라 `PlayerState`의 복제 주기를 초당 30번으로 올렸습니다.

* **왜 30번인가**: 약 33ms마다 보낼 기회가 있으면, 남는 차이가 60fps 기준 두 프레임 정도라 눈에 띄지 않을 것으로 봤습니다.
* **비용은 괜찮은가**: 이 값은 초당 보낼 수 있는 최대 횟수입니다. 태그는 바뀌지 않으면 전송되지 않는 것을 엔진 코드로 확인해, 비용이 크지 않다고 판단했습니다.

**결과**: 같은 방법으로 다시 재니 **36ms**로 줄었고, 모션과 무기, 자세가 함께 바뀌어 보였습니다. 오래 풀지 못했던 [4번 사례](#case-4)의 끊김도 이때 함께 풀렸습니다.

<img src="Docs/img/Combat/무기장착자세전환결과.gif" width="750">

> 💡 **배운 점**<br>
> 문제의 시작은 애니메이션 동기화를 상태 태그에 맡긴 설계였습니다. GAS의 복제 기능은 편하지만, 태그가 도착하는 속도는 ASC의 복제 주기에 묶입니다. 그래서 자세 하나를 부드럽게 바꾸려고 ASC 전체의 주기를 건드려야 했습니다. 지금은 이 방법으로 충분하지만, **프로젝트가 더 커지거나 ASC 동기화를 깊게 최적화해야 한다면 애니메이션은 태그 복제에 맡기지 않고 RPC로 전용 경로를 만드는 것**이 좋다고 생각합니다. 편한 기능을 고를 때는 그 기능이 무엇에 함께 묶이는지도 봐야 합니다.

---

<a id="case-6"></a>

### 6. 2배속 공격의 후반부가 판정되지 않던 문제

[![디버깅 기록: 전체 과정 보기](https://img.shields.io/badge/디버깅_기록-전체_과정_보기-111111?style=for-the-badge&logo=notion&logoColor=white&labelColor=FF0000)](https://sprout-whitefish-298.notion.site/3902a74e9c6f80d2b8c1eb5027a39905?pvs=143)
[![설계 문서: Montage.md](https://img.shields.io/badge/설계_문서-Montage.md-6B7280?style=for-the-badge&logo=markdown&logoColor=white&labelColor=111111)](Docs/Tech/Gameplay/Montage.md)
[![C++ 코드: 블렌드 시간 계산](https://img.shields.io/badge/C%2B%2B_코드-블렌드_시간_계산-111111?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=00599C)](https://github.com/doyphy/chain-burst/blob/v0.24.3/Source/ChainBurst/Private/AnimInstances/CBCharacterAnimInstance.cpp#L162-L198)

**문제: 공격이 빨라질수록 판정 범위가 줄어듦**

공격 속도가 오르면 공격 몽타주를 그만큼 빠르게 재생합니다. 그런데 2배속에서는 스윙의 앞부분만 판정되고 뒷부분은 비어 있었습니다. 시작하는 위치는 같은데, 빠를수록 더 일찍 끝났습니다.

<img src="Docs/img/Combat/배속별판정범위.png" width="750">

**첫 의심: 프레임마다 검사해서 끝이 잘린다**

무기 판정은 매 프레임 무기의 소켓 위치를 읽어 검사합니다. 공격이 빨라지면 같은 스윙을 더 적은 프레임에 지나갑니다. 실제로 판정 구간을 지나는 데 1배속은 12프레임, 2배속은 7프레임이 걸렸습니다. 그래서 프레임 사이에서 스윙의 끝부분이 잘린다고 생각했고, 구간이 끝날 때 한 번 더 검사하게 했습니다. 하지만 결과는 그대로였고, 이 검사는 안전장치로만 남겨 두었습니다.

**고민: 판정 방식을 바꿔야 할까**

원인이 프레임이라고 믿었기 때문에, 고민도 "프레임에 영향받지 않는 판정"에만 머물렀습니다.

| 검토한 방법 | 고민한 점 |
|---|---|
| 공격마다 범위를 미리 정해 한 번에 검사 | 단순하지만, 공격을 만들 때마다 범위를 직접 입력해야 함 |
| 무기가 움직인 거리에 맞춰 잘게 나눠 검사 | 입력할 값은 없지만, 판정 코드가 더 복잡해짐 |

그런데 방식을 비교하다 보니 이상한 점이 있었습니다. **구간이 끝날 때 한 번 더 검사하는데도, 왜 끝까지 판정되지 않을까?** 원인을 잘못 짚었을 수 있다고 보고, 방식을 바꾸기 전에 무기의 위치부터 재 보기로 했습니다.

**추적: 의심되는 것을 하나씩 재서 지우기**

프레임마다 몽타주의 재생 위치와 무기 끝의 위치를 로그로 남겨, 1배속과 2배속을 비교했습니다.

| 의심한 원인 | 확인한 방법 | 결과 |
|---|---|---|
| 마지막 조각을 놓침 | 추가한 검사가 읽은 위치를 기록 | 바로 앞 검사와 같은 프레임, 같은 위치라 효과가 없음 |
| 몽타주가 2배로 재생되지 않음 | 프레임마다 재생 위치를 기록 | 정확히 2배로 진행 |
| 엔진이 애니메이션 갱신을 건너뜀 (URO) | 이 최적화를 끄고 다시 측정 | 로그가 그대로임 |
| 무기가 손을 늦게 따라감 | 손과 무기 사이의 거리를 기록 | 20cm로 거의 일정함 |
| **이전 동작과 섞이는 시간(블렌드)** | 블렌드 시간을 0초로 바꿔 다시 측정 | 2배속에서 똑같이 7프레임인데도 스윙 끝까지 감 → **원인** |

프레임 수도, 판정 코드도 문제가 아니었습니다. 판정 코드는 무기가 있는 위치를 제대로 검사하고 있었고, **판정하는 동안 무기가 끝까지 휘둘러지지 않은 것**이 문제였습니다.

**원인: 몽타주와 블렌드의 시간 기준이 다름**

<img src="Docs/img/Combat/공격속도블렌드보정.png" width="750">

판정은 몽타주에 표시해 둔 구간(애님 노티파이)에서만 합니다. 몽타주는 재생 속도에 따라 빨라지지만, 블렌드 시간은 재생 속도와 상관없이 실제 시간으로 흐릅니다. 그래서 공격이 빨라질수록 블렌드가 몽타주를 덮는 구간이 길어집니다.

블렌드 0.25초는 2배속에서 몽타주 0.5초만큼을 덮어, 판정 구간이 모두 그 안에 들어갔습니다. 이전 자세가 섞인 만큼 무기 소켓의 위치가 달라졌고, 그 위치를 따라가는 판정 범위도 짧아졌습니다.

**해결: 블렌드 시간도 재생 속도로 나누기**

블렌드를 아예 없애면 자세가 뚝 끊겨 보입니다. 그래서 블렌드 시간을 재생 속도로 나눠, 몇 배속이든 몽타주의 같은 지점에서 블렌드가 끝나게 했습니다. 1배속의 부드러움은 그대로입니다.

```cpp
// 몽타주에 설정한 블렌드를 가져와 시간만 재생 속도에 맞춤 (간추린 코드)
FAlphaBlendArgs BlendInArgs = Montage->GetBlendInArgs();
BlendInArgs.BlendTime /= PlayRate;
Montage_PlayWithBlendIn(Montage, BlendInArgs, PlayRate);
```

이후 공격이 끝날 때의 블렌드에도 같은 보정을 넣어, 빠른 공격에서 뒷부분의 판정과 입력 구간이 잘리지 않게 했습니다.

> 💡 **배운 점**<br>
> 당연히 트레이스 코드의 문제라고 생각해 거기에만 매몰되어 있었는데, 원인은 애니메이션 설정에 있었습니다. **문제가 보이는 곳과 원인이 있는 곳은 다를 수 있다**는 것을 알게 되면서 시야가 넓어졌습니다. 주의할 점도 확실히 알게 되었습니다. 블렌드가 덮는 구간에서는 자세가 정확하지 않으니 애님 노티파이의 위치를 조심해야 하고, 애니메이션 배속을 바꾸면 블렌드 시간도 함께 맞춰야 합니다.<br>
> 게임 엔진은 코딩만 잘해서는 다루기 어렵다고 느꼈습니다. 엔진의 기본 지식과 사용 방법, 설정값을 이해하는 것, 그리고 직접 겪은 시행착오가 그만큼 중요했습니다. 이 과정을 거치며 애니메이션을 다루는 일에도 많이 익숙해졌습니다.

---

<a id="case-7"></a>

### 7. 닫힌 방이 LAN 목록에 계속 남던 문제

[![디버깅 기록: 전체 과정 보기](https://img.shields.io/badge/디버깅_기록-전체_과정_보기-111111?style=for-the-badge&logo=notion&logoColor=white&labelColor=FF0000)](https://sprout-whitefish-298.notion.site/3ca2a74e9c6f804b9f02dd80c6c56b11?pvs=143)
[![설계 문서: Session.md](https://img.shields.io/badge/설계_문서-Session.md-6B7280?style=for-the-badge&logo=markdown&logoColor=white&labelColor=111111)](Docs/Tech/Flow/Session.md)
[![C++ 코드: 온라인 서비스 재생성](https://img.shields.io/badge/C%2B%2B_코드-온라인_서비스_재생성-111111?style=for-the-badge&logo=cplusplus&logoColor=white&labelColor=00599C)](https://github.com/doyphy/chain-burst/blob/v0.24.3/Source/ChainBurst/Private/Core/CBSessionSubsystem.cpp#L177-L209)

**문제: 이미 닫은 방이 다시 검색됨**

LAN에서 방을 만들었다가 나간 뒤 다시 검색하면, 이미 닫은 방이 목록에 함께 나왔습니다. 방을 만들고 검색하기를 반복할수록 목록이 늘어났습니다.

**첫 의심: 방이 제대로 닫히지 않았다**

방을 닫는 코드나 검색이 잘못됐다고 생각했습니다. 그런데 두 프로세스를 띄워 살펴보니 이상한 점이 있었습니다.

* 방을 연 쪽이 나가면, 닫힌 방들도 목록에서 **함께** 사라짐
* 그 프로세스를 껐다 켜면 다시 정상으로 돌아옴
* 끄지 않은 다른 프로세스가 방을 열면, 닫힌 방들이 다시 나타남

<img src="Docs/img/Multiplay/닫힌방검색화면.png" width="750">

닫힌 방이 혼자 살아 있는 것이 아니라, **누군가 대신 알리고 있다**는 뜻이었습니다.

**원인: 당연하다고 생각한 것이 모두 달랐음**

엔진의 세션 코드를 따라가며 하나씩 확인했습니다.

| 당연하다고 생각한 것 | 실제 동작 |
|---|---|
| 목록에 남아 있으니, 방이 닫히지 않은 것이다 | 방은 제대로 닫힘 |
| 방은 그 방을 만든 쪽만 알린다 | 방을 연 쪽이 자기 캐시에 있는 방을 **전부** 알림. 누가 만든 방인지는 검사하지 않음 |
| 방이 닫히면 다른 쪽의 캐시에서도 지워진다 | 닫혔다고 알려 줄 방법이 없어, 검색으로 본 방은 프로세스를 끌 때까지 캐시에 남음 |
| 캐시가 잘못됐다면 내 검색 결과도 이상해야 한다 | 검색 결과는 따로 관리하고 매번 비움. **문제를 퍼뜨리는 쪽은 자기 화면에서 알 수 없음** |

**확인: 분석대로 재현되는지 실험**

<img src="Docs/img/Multiplay/닫힌방재등장과정.png" width="750">

두 프로세스에서 방을 차례로 열고 닫으며 검색했습니다. B가 검색으로 본 방은 3개였고, B가 방을 열자 A의 목록에 닫힌 방이 정확히 3개 더 나왔습니다. 온라인(EOS)에서도 같은 캐시가 쌓이지만, 방 목록을 서버가 관리해 다른 플레이어에게 묻지 않으므로 문제가 드러나지 않습니다.

**해결: 방을 열기 직전에 캐시 비우기**

| 검토한 방법 | 판단 |
|---|---|
| 검색 결과에서 닫힌 방 걸러내기 | 받은 정보만으로는 열린 방인지 닫힌 방인지 구분할 수 없음 |
| 방에서 나갈 때 캐시 비우기 | 나간 뒤에 검색하면 다시 쌓임 |
| **방을 열기 직전에 캐시 비우기** | 캐시는 검색할 때 쌓이고 방을 열 때 드러나므로, 그 사이에 한 번만 비우면 됨 → **선택** |

이 캐시는 엔진 안에 있어 닫힌 방만 골라 지울 수 없습니다. 그래서 온라인 서비스를 통째로 새로 만들어, 프로세스를 껐다 켠 것과 같은 상태로 되돌립니다.

```cpp
// 방을 만들기 직전에 호출 (간추린 코드)
void UCBSessionSubsystem::Local_ResetOnlineServices()
{
    if (!Local_IsLANMode()) return;  // EOS에서는 필요 없고, 서비스를 지우면 로그인까지 풀림
    if (bHasActiveSession) return;   // 이미 방에 들어가 있으면 건드리지 않음

    DestroyService(EOnlineServices::Null, InstanceName);  // 다음에 쓸 때 빈 캐시로 새로 만들어짐
    FoundSessions.Reset();           // 지난 검색 결과도 더는 쓸 수 없으므로 함께 비움
    FoundSessionIds.Reset();
}
```

**감수한 것**: 검색하는 도중에 방을 만들면 진행 중인 검색이 끊깁니다. 이 경우를 처리하는 코드를 더하는 대신, 검색하는 동안 버튼을 모두 잠갔습니다. LAN 검색은 엔진이 5초로 고정해 두어, 그동안은 기다려야 합니다.

> 💡 **배운 점**<br>
> 언리얼의 온라인 세션 프레임워크(`OnlineServices`)는 에픽이 공식으로 제공하는 만큼, 예외 처리까지 되어 있어 쉽게 쓸 수 있을 것이라고 믿었습니다. 하지만 방을 알리는 방식은 LAN과 온라인이 서로 달랐고, LAN에서는 검색으로 본 방까지 함께 알렸습니다. 왜 이런 경우를 고려하지 않았을지 의문이 들 만큼 예상 밖이었습니다.<br>
> 일반적인 상식이 통하지 않아 원인을 분석하고 이해하는 과정이 힘들었고, 관련 엔진 코드를 모두 확인하고 나서야 고칠 수 있었습니다. **잘 만들어진 공식 프레임워크도 모든 상황을 대신 처리해 주지는 않는다**는 것을 깊게 느꼈습니다. 고생한 만큼, 완전히 이해했을 때의 쾌감이 커서 지금도 기억에 남는 문제입니다.

---

<a id="case-8"></a>

### 8. 보스가 처음 등장할 때의 멈춤을 고치지 않기로 한 이유

**문제: 처음 나올 때만 화면이 멈춤**

최적화할 곳을 찾으려고 언리얼 인사이트로 플레이를 기록했습니다. 평균 프레임은 괜찮았지만 보스와 졸개가 **처음** 나올 때 화면이 최대 165ms 멈췄습니다. 같은 보스를 두 번째로 소환했을 때는 멈추지 않았습니다.

**첫 의심: 에셋을 불러오느라 멈춘다**

처음에만 멈추니 에셋 로딩을 의심했습니다. 하지만 구현할 때부터 캐릭터 에셋은 소프트 참조로 두고 비동기로 불러오게 했고, 기록에도 로딩을 기다리느라 멈춘 흔적은 없었습니다.

**추적: 멈춘 프레임이 실제로 한 일 보기**

느린 프레임 15개를 하나씩 확인해 보니 **10개가 PSO 생성** 때문이었습니다. 나머지는 메시 데이터 읽기나 나이아가라 컴파일처럼 대부분 에셋을 준비하는 작업이었고, 이 두 가지는 패키징한 게임에는 없었습니다.

PSO는 셰이더와 그리기 설정을 GPU용으로 묶은 것으로, 처음 그릴 때 준비되어 있지 않으면 그 자리에서 만드느라 화면이 멈춥니다. 에셋을 미리 불러와도 막을 수 없는 멈춤이었습니다.

<img src="Docs/img/Optimization/멈춘프레임원인.png" width="750">

**고치기 전에 확인: 실제 게임에서도 멈출까**

에디터로 실행한 기록이라, 고치기 전에 패키징한 게임에서 다시 쟀습니다.

| | 에디터 실행 | 패키징한 게임 |
|---|---|---|
| 첫 보스 등장 때 가장 긴 프레임 | 127ms | **42ms** |
| 첫 졸개 등장 때 가장 긴 프레임 | 165ms | **17ms** |
| 보스 소환부터 등장 모션까지 | 1.8초 | **0.14초** |

<img src="Docs/img/Optimization/첫등장프레임비교.png" width="750">

엔진 코드를 확인해 보니, PSO를 미리 만들어 두는 기능이 **에디터 빌드에서는 꺼져 있었습니다.** 패키징한 게임에서는 최대 275ms가 걸리는 PSO도 뒤쪽 스레드에서 만들어져 화면이 거의 멈추지 않았습니다.

<img src="Docs/img/Optimization/뒤쪽스레드PSO준비.png" width="750">

**결정: 고치지 않기**

| 검토한 방법 | 판단 |
|---|---|
| 보스 등장 카운트다운 동안 에셋 미리 불러오기 | 줄일 수 있는 시간이 0.14초뿐인데, 보스 구역이 캐릭터의 에셋까지 알아야 함 |
| 보고 있지 않거나 당장 영향을 주지 않는 대상의 동작을 미루거나 멈추기 | 게임 스레드가 일하는 시간이 프레임당 약 3ms뿐이라, 더 줄여도 프레임이 거의 오르지 않음 |
| 필요한 PSO를 직접 준비하기 | 엔진이 이미 하고 있는 일 |
| **그대로 두기** | 남은 멈춤은 두 프레임(42ms, 39ms)뿐 → **선택** |

평균 프레임을 정하는 것도 C++ 코드가 아니라 GPU였습니다. 더 올리려면 코드보다 그래픽 설정을 조정해야 합니다.

**확인하지 못한 것**: RTX 3070에서 혼자 플레이하며 한 번씩 잰 결과입니다. 적이 늘어나는 멀티플레이 호스트와 낮은 사양의 PC에서는 다시 재야 합니다.

> 💡 **배운 점**<br>
> 아키텍처를 설계하고 기능을 구현할 때부터 소프트 참조나 비동기 로딩처럼 기본적인 최적화는 챙겨 왔습니다. 그래서 에디터에서 적이 처음 나올 때마다 프레임이 떨어지는 것을 보고, 무엇을 더 해야 할지 고민이 많았습니다. 미리 불러오기, 플레이어가 보고 있지 않거나 당장 영향을 주지 않는 대상의 동작을 미루거나 멈추기 등 여러 방법을 찾아봤습니다.<br>
> 실제 게임에서는 멈춤이 크지 않아 적용하지 않았지만, 이 과정에서 다양한 최적화 방법을 알게 됐습니다. 무엇보다 **언리얼 인사이트로 원인을 직접 확인하고, 고칠 필요가 있는지 판단하는 법**을 배웠습니다.

---

## 📂 더 보기

<details>
<summary><b>🧩 그 외 설계·선택 사례 (7건) 펼쳐보기</b></summary>

#### C SDK 콜백이 사라진 객체를 가리키지 않게

* **배경**: 한 빌드에서 LAN과 EOS P2P를 모두 지원합니다. 제공자별 차이는 `UCBAuthSubsystem` 하나에 모아, 세션 코드는 어느 쪽인지 모르게 했습니다.
* **문제**: 기기 계정 생성은 엔진이 감싸 주지 않아 EOS C SDK를 직접 호출합니다. 콜백은 `void*` 하나만 전달하므로 `this`를 그대로 넘기면, 응답 전에 객체가 사라졌을 때 댕글링 포인터가 됩니다.
* **해결**: 약참조를 담은 컨텍스트를 힙에 만들어 넘깁니다. 콜백 첫 줄에서 `TUniquePtr`가 소유권을 받아 어떤 경로로 끝나도 해제되고, 약참조가 유효할 때만 진행합니다.
* **호출 순서**: SDK 매니저는 플랫폼 핸들을 약참조로만 캐시합니다. 온라인 서비스를 먼저 만들어 강참조를 확보해야 플랫폼이 바로 파괴되지 않고 콜백이 돌아옵니다.

#### 리스폰해도 이전 캐릭터의 상태가 남는 문제

* **설계**: GAS의 `AbilitySystemComponent`(ASC, 스킬·상태·스탯 관리)를 플레이어는 `PlayerState`에 두었습니다. 리스폰하거나 무기를 바꿔도 레벨업 효과가 유지되어야 하기 때문입니다. 한꺼번에 많이 나오는 AI는 캐릭터가 직접 소유하고, 복제 모드를 `Minimal`로 낮췄습니다.
* **문제**: 플레이어는 캐릭터가 파괴돼도 ASC가 남습니다. 캐릭터만 정리하면 세 가지가 어긋납니다.
  1. 리스폰할 때마다 무기 공격력 효과가 쌓여 공격력이 계속 올라갑니다.
  2. 이전 캐릭터의 전투 상태 태그가 남아, 새 캐릭터가 무기를 칼집에 둔 채 전투 상태로 시작합니다.
  3. 끝나지 않은 사망 어빌리티가 남아 두 번째 사망이 처리되지 않습니다.
* **해결**: 붙인 쪽이 떼는 것을 원칙으로 삼았습니다.
  * 무기 파괴, 공격력 효과 회수, 전투 태그 정리는 컴뱃 컴포넌트의 `EndPlay` 한 곳에 모았습니다. 사망, 캐릭터 교체, 맵 이동이 모두 이 경로를 지납니다.
  * 로드아웃이 준 어빌리티와 효과는 핸들을 기록하는 전용 함수로만 부여해, 교체할 때 그만큼만 회수합니다. 끝까지 유지할 레벨업 효과는 이 기록에 넣지 않습니다.
  * 마지막 자세를 유지하는 몽타주는 끝났다는 신호가 오지 않으므로, 재생 직후 어빌리티를 종료합니다.

#### 비동기 초기화 순서를 통제하는 준비 완료 신호

<img src="Docs/img/Character/캐릭터초기화.png" width="750">

* **문제**: 캐릭터가 스폰된 직후에는 `PlayerState` 복제와 에셋 비동기 로드 중 무엇이 먼저 끝날지 알 수 없습니다. 이때 ASC나 데이터에 접근하면 크래시하거나 초기화가 빠집니다.
* **해결**: 캐릭터에 `Uninitialized → Initializing → Ready` 상태를 두고 준비가 끝나면 한 번만 알립니다. 로드가 실패해도 반드시 완료까지 도달해 캐릭터가 잠기지 않습니다.
* **재사용**: 컴포넌트와 애님 인스턴스의 부모 클래스에 "이미 준비됐으면 바로 실행, 아니면 기다렸다가 한 번 실행"을 넣어, 자식은 `OnCharacterSystemReady()`만 구현합니다.
* **의상 연타**: 비동기 로드가 끝나는 순서는 뒤집힐 수 있어, 부위별 마지막 요청과 다르면 늦게 온 결과를 버립니다.

#### 컴뱃 컴포넌트를 고치지 않고 추가한 맨손 몬스터 (`ACBBodyWeapon`)

<img src="Docs/img/Combat/본체무기.png" width="750">

* **문제**: 무기 등록, 공격력, 트레이스, 서버 검증이 모두 무기 액터를 기준으로 만들어진 상태에서 발톱과 이빨로 공격하는 몬스터가 필요했습니다.
* **선택**: 곳곳에 맨손 분기를 넣는 대신 메시 없는 무기를 만들었습니다. 무기 베이스의 위치 조회 함수 2개를 가상 함수로 바꾸고, 이 무기만 캐릭터 본체의 소켓을 읽게 했습니다.
* **주의한 점**: 소켓 이름이 틀리면 오류 없이 캐릭터 원점이 반환되므로, 처음 한 번 검사해 경고를 남깁니다.

#### 설계 단계에서 줄인 비용

따로 측정하지는 않았고, 구조를 정할 때 불필요한 전송과 연산을 피한 항목입니다.

<img src="Docs/img/Locomotion/물리태그비복제.png" width="750">

| 항목 | 방법 |
|---|---|
| 이동 상태 태그 | 이미 복제되는 속도와 이동 모드로 각 머신이 계산해, 태그는 복제하지 않음 |
| 캐릭터 회전 | 목표 각도가 0.1° 넘게 바뀔 때만 비신뢰 RPC로 보내고 각 머신이 보간 |
| 의상 | 메시 대신 부위별 태그만 복제하고 각 머신이 조립 |
| 무기 판정 Tick | 평소에는 끄고 공격 판정 구간에만 켬 |

* **이동 상태 태그의 경계 처리**: 대기 상태는 속도 10 이하에서 들어가고 15를 넘어야 나와, 경계에서 상태가 깜빡이지 않습니다. 공중과 달리기는 Tick 대신 이벤트로 갱신합니다.

#### AI 타겟 선정: 자주 바뀌지도, 한 명만 쫓지도 않게

<img src="Docs/img/AI/보스집중규칙.png" width="750">

* **감지**: 시야와 소리만으로는 등 뒤에서 가만히 때리는 플레이어를 알아채지 못해 피해 감각을 더했습니다. 한 감각이 만료돼도 다른 감각이 살아 있으면 타겟을 유지합니다.
* **일반 적**: 거리·시야·최근 피격으로 점수를 매기고, 새 후보가 현재 타겟의 1.25배를 넘을 때만 바꿉니다.
* **보스**: 5초 동안 자신을 때리지 않은 타겟은 다시 고르고, 한 명을 12초 쫓으면 다른 플레이어로 넘어갑니다.

#### 모션 매칭 대신 상태 머신

* **시도**: 이동 애니메이션에 모션 매칭을 먼저 적용하고 Rewind Debugger로 포즈 점수를 추적했습니다. 보유한 애니메이션 수가 적어 포즈가 튀고 끊겼습니다.
* **선택**: 지금 가진 에셋에서 조작감을 제어하기 쉬운 상태 머신으로 바꿨습니다. 출발과 정지는 최대 속도 대비 현재 속도로 판정하고, 급반전은 이동 입력을 잠깐 잠가 기존 정지·출발 동작으로 표현합니다. 전이는 관성화로 통일했습니다.

</details>

<details>
<summary><b>📋 그 외 트러블슈팅 (7건 · 노션 디버깅 원문 링크) 펼쳐보기</b></summary>

| 증상 (링크는 노션 기록) | 원인 → 해결 |
|---|---|
| [원격 화면에서 캐릭터 메시가 공중에 뜸](https://sprout-whitefish-298.notion.site/3a32a74e9c6f8005bb5ed2b06222a3bb?pvs=143) | 네트워크 보간의 기준 위치가 스폰 때 한 번만 저장됨 → 로드아웃이 메시 위치를 바꿀 때 기준값도 다시 저장 |
| [모션 워핑이 멀어지는 타겟을 끝까지 따라감](https://sprout-whitefish-298.notion.site/AI-v1-3-3ce2a74e9c6f80ad84e4fa63a07b81eb?pvs=143) | 엔진의 속도 제한은 이동이 없는 제자리 클립에 적용되지 않음 → `SkewWarp`를 상속해 최대 이동 거리를 제한하고 회전은 유지 |
| [출발·정지 도중 이동 속도 단계가 바뀌면 동작이 끊김](https://sprout-whitefish-298.notion.site/v1-9-39b2a74e9c6f80f2a119fedcd56840d5?pvs=143) | 재생 중 클립이 매 프레임 다시 선택됨 → 상태에 들어갈 때의 단계를 저장해 고정 |
| [급격한 방향 전환에서 상체가 뒤틀림](https://sprout-whitefish-298.notion.site/v1-6_-39a2a74e9c6f807b98d0f05389a31183?pvs=143) | 크로스페이드 중 반대 방향 포즈가 섞임 → 전이를 관성화로 교체 |
| [무기 장착 몽타주가 끝난 뒤에야 전투 포즈로 바뀜](https://sprout-whitefish-298.notion.site/3c52a74e9c6f80288516fb62f5b60f1e?pvs=143) | 전신 슬롯 재생 중 아래쪽 포즈 갱신이 멈춤 → 슬롯의 소스 포즈 상시 업데이트 옵션 사용 |
| [이동 중 루트모션을 재생하면 방향이 끌려감](https://sprout-whitefish-298.notion.site/3c52a74e9c6f808aab36d946d38cb144?pvs=143) | 회전 컴포넌트가 매 틱 회전을 덮어써 이동 기준축이 틀어짐 → 루트모션 재생 중 회전 갱신 중단 |
| [적과 부딪히면 멀리 튕겨나감](https://sprout-whitefish-298.notion.site/3d12a74e9c6f80299a41fb8452c610bb?pvs=143) | 적의 캡슐을 발판으로 인식해 적의 이동 속도가 더해짐 → 캡슐 위에 서지 못하게 하고 겹침 밀어내기 거리를 제한 |

</details>

<details>
<summary><b>🛠 개발 방식과 직접 만든 도구 펼쳐보기</b></summary>

* **설계 문서와 코드 동기화**: 시스템마다 역할 경계와 거쳐 온 대안을 `Docs/Tech/` 문서(33개)로 정리하고, 코드를 바꿀 때 함께 갱신했습니다. AI 코딩 도구(`Claude Code`)를 쓸 때도 [전역 규칙](CLAUDE.md)과 [설계 검토 절차](Docs/Tech/Conventions/DesignReview.md)를 거쳐 구조를 직접 검토·승인한 뒤 구현했고, 에디터 멀티플레이 환경에서 직접 검증했습니다.
* **머티리얼 플래그 복구 명령** ([CBMaterialFixCommand.cpp](Source/ChainBurst/Private/Editor/CBMaterialFixCommand.cpp)): 일부 서드파티 머티리얼에서 마스크 입력이 무시됐습니다. 원인인 내부 플래그 2개가 에디터와 Python에 노출되지 않아, 조건에 맞는 머티리얼을 찾아 고치는 에디터 전용 콘솔 명령을 C++로 만들었습니다.
* **본 구조 비교 스크립트** ([skeleton_diff.py](Tools/skeleton_diff.py)): 언리얼의 호환 스켈레톤 기능은 본 구조를 검사하지 않아, 부모 관계가 다르면 경고 없이 포즈가 망가집니다. 새 메시를 연결하기 전에 빠진 본과 부모 불일치를 찾아줍니다.

</details>

<details>
<summary><b>📚 설계 문서 펼쳐보기</b></summary>

**시스템별 요약 10편** (처음 보신다면 여기부터)

| 문서 | 내용 |
|---|---|
| [1. 캐릭터 아키텍처](Docs/SubReadme/01-character-architecture.md) | 캐릭터 계층 구조와 로드아웃 적용, 초기화 흐름 |
| [2. 어빌리티 아키텍처](Docs/SubReadme/02-ability-architecture.md) | 어빌리티 계층과 기능 조각(`Fragment`), 종류별 실행 흐름 |
| [3. 액션 시스템](Docs/SubReadme/03-action-system.md) | 몽타주 재생·정지·섹션 점프 경로와 액션 어빌리티 동기화 |
| [4. 이동/로코모션 시스템](Docs/SubReadme/04-locomotion-system.md) | 개이트 태그 로컬 미러링·회전·입력 잠금 피벗 처리와 애님BP |
| [5. 입력 시스템](Docs/SubReadme/05-input-system.md) | EnhancedInput 태그 바인딩 구조와 역할 분리 |
| [6. 전투 시스템](Docs/SubReadme/06-combat-system.md) | 무기·본체 무기 구조, 등록과 수명, 분할 스윕과 서버 히트 검증 |
| [7. 멀티플레이 구조](Docs/SubReadme/07-multiplayer-architecture.md) | LAN/EOS 로그인·세션 생성·검색·참가 흐름과 접속 실패 복귀 처리 |
| [8. AI 전투](Docs/SubReadme/08-AI-combat.md) | 세 감각 감지, 타겟 점수·보스 집중 규칙, BT 커스텀 노드와 전투 사이클 |
| [9. 의상 시스템](Docs/SubReadme/09-cosmetic-system.md) | 모듈러 메시 의상 카탈로그, 비동기 교체 및 조합 태그 복제 |
| [10. 로비 구조](Docs/SubReadme/10-lobby-system.md) | 로비의 요청·검증·복제 상태 분리, 닉네임·캐릭터 변경·준비와 매치 시작 |

**자세한 설계 기록 33편**

| 폴더 | 내용 |
|---|---|
| [Conventions](Docs/Tech/Conventions) | 멀티플레이와 코딩 규칙, 에셋 참조 기준, 설계 검토 절차 |
| [Foundation](Docs/Tech/Foundation) | 캐릭터 초기화, ASC 소유, 로드아웃, 태그, 팀 |
| [Gameplay](Docs/Tech/Gameplay) | 어빌리티, 전투, 몽타주, 이동, AI, 레벨업, 보스 구역 |
| [Presentation](Docs/Tech/Presentation) | 애니메이션, UI, 의상, 음악, 조명 |
| [Flow](Docs/Tech/Flow) | 레벨 이동, 접속과 세션, 로비 |

문서별 설명은 [CLAUDE.md](CLAUDE.md)에 있습니다.

</details>

---

<a id="main-classes"></a>

## 📁 주요 클래스 소스 코드

게임의 중심이 되는 클래스를 역할별로 정리했습니다. 헤더는 `Public`, 구현은 `Private` 폴더에 있고, `└`는 위 클래스를 상속했다는 뜻입니다.

### 캐릭터

| 클래스 | 역할 | 헤더 | 구현 |
|---|---|:---:|:---:|
| `ACBBaseCharacter` | 모든 캐릭터의 부모. 초기화 상태와 준비 완료 신호, 공통 컴포넌트 관리 | [.h](Source/ChainBurst/Public/Characters/CBBaseCharacter.h) | [.cpp](Source/ChainBurst/Private/Characters/CBBaseCharacter.cpp) |
| └&nbsp;`ACBChaserCharacter` | 플레이어 캐릭터. 입력, 카메라, 회전, 의상 컴포넌트를 더함 | [.h](Source/ChainBurst/Public/Characters/CBChaserCharacter.h) | [.cpp](Source/ChainBurst/Private/Characters/CBChaserCharacter.cpp) |
| └&nbsp;`ACBAICharacter` | AI의 공통 부모. AI 초기화와 사망 처리 | [.h](Source/ChainBurst/Public/Characters/CBAICharacter.h) | [.cpp](Source/ChainBurst/Private/Characters/CBAICharacter.cpp) |
| &nbsp;&nbsp;&nbsp;&nbsp;└&nbsp;`ACBOutlawCharacter` | 보스와 엘리트 몬스터 | [.h](Source/ChainBurst/Public/Characters/CBOutlawCharacter.h) | [.cpp](Source/ChainBurst/Private/Characters/CBOutlawCharacter.cpp) |
| &nbsp;&nbsp;&nbsp;&nbsp;└&nbsp;`ACBRogueCharacter` | 일반 몬스터. 최소한의 구성만 가짐 | [.h](Source/ChainBurst/Public/Characters/CBRogueCharacter.h) | [.cpp](Source/ChainBurst/Private/Characters/CBRogueCharacter.cpp) |

구조 설명: [캐릭터 아키텍처](Docs/SubReadme/01-character-architecture.md)

### 어빌리티

| 클래스 | 역할 | 헤더 | 구현 |
|---|---|:---:|:---:|
| `UCBGameplayAbility` | 모든 어빌리티의 부모. 발동 조건 같은 공통 규칙만 가짐 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/CBGameplayAbility.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/CBGameplayAbility.cpp) |
| └&nbsp;`UCBActionAbility` | 몽타주를 쓰는 어빌리티의 부모. 재생과 정지를 모든 화면에 동기화 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/CBActionAbility.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/CBActionAbility.cpp) |
| &nbsp;&nbsp;&nbsp;&nbsp;└&nbsp;`UCBInputActionAbility` | 입력으로 발동. 콤보처럼 이어지는 입력 처리 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/CBInputActionAbility.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/CBInputActionAbility.cpp) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└&nbsp;`UCBChaserAttackAbility` | 플레이어 공격 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/Combat/CBChaserAttackAbility.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/Combat/CBChaserAttackAbility.cpp) |
| &nbsp;&nbsp;&nbsp;&nbsp;└&nbsp;`UCBEventActionAbility` | 피격, 사망처럼 이벤트를 받아 자동으로 발동 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/CBEventActionAbility.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/CBEventActionAbility.cpp) |
| &nbsp;&nbsp;&nbsp;&nbsp;└&nbsp;`UCBAIAttackAbility` | AI 공격. 아래 공격 조각 세 개를 조립해 사용 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/Combat/CBAIAttackAbility.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/Combat/CBAIAttackAbility.cpp) |

**어빌리티가 가져다 쓰는 공격 조각** (상속하지 않고 멤버로 소유)

| 클래스 | 역할 | 헤더 | 구현 |
|---|---|:---:|:---:|
| `UCBFragment_WeaponTrace` | 무기가 지나간 자리를 검사하는 근접 공격 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/Fragments/CBFragment_WeaponTrace.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/Fragments/CBFragment_WeaponTrace.cpp) |
| `UCBFragment_AreaAttack` | 지정한 범위 안의 적을 모두 맞히는 범위 공격 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/Fragments/CBFragment_AreaAttack.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/Fragments/CBFragment_AreaAttack.cpp) |
| `UCBFragment_Projectile` | 타겟을 조준해 투사체를 발사 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/Fragments/CBFragment_Projectile.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/Fragments/CBFragment_Projectile.cpp) |

구조 설명: [어빌리티 아키텍처](Docs/SubReadme/02-ability-architecture.md) · 나머지 어빌리티: [Abilities 폴더](Source/ChainBurst/Private/AbilitySystem/Abilities)

### 이동

입력, 속도, 회전, 애니메이션을 서로 다른 클래스가 맡습니다. 걷기, 달리기, 질주 상태(개이트)는 태그 하나로 공유해서, 가속을 맡은 클래스와 회전을 맡은 클래스가 서로를 참조하지 않습니다. 상태별 수치는 데이터에 모아 코드를 고치지 않고 조정합니다.

<img src="Docs/img/Locomotion/로코모션구조.png" width="750">

| 클래스 | 역할 | 헤더 | 구현 |
|---|---|:---:|:---:|
| `UCBInputManagerComponent` | **입력**: 이동 입력을 처리하고 급반전을 감지 | [.h](Source/ChainBurst/Public/Components/Input/CBInputManagerComponent.h) | [.cpp](Source/ChainBurst/Private/Components/Input/CBInputManagerComponent.cpp) |
| `UCBGAChangeSpeed` | **속도**: 걷기와 질주. 속도와 상태 태그를 함께 적용 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/Movement/CBGAChangeSpeed.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/Movement/CBGAChangeSpeed.cpp) |
| `UCBGADash` | **대시**: 누른 방향을 서버로 보내 같은 방향으로 이동 | [.h](Source/ChainBurst/Public/AbilitySystem/Abilities/Movement/CBGADash.h) | [.cpp](Source/ChainBurst/Private/AbilitySystem/Abilities/Movement/CBGADash.cpp) |
| `UCBLocomotionProcessor` | **가속과 감속**: 상태에 맞는 값을 적용하고 정지, 공중 상태를 표시 | [.h](Source/ChainBurst/Public/Components/Movement/CBLocomotionProcessor.h) | [.cpp](Source/ChainBurst/Private/Components/Movement/CBLocomotionProcessor.cpp) |
| `UCBCharacterRotationComponent` | **회전**: 상태에 따라 카메라나 이동 방향을 바라봄 | [.h](Source/ChainBurst/Public/Components/Movement/CBCharacterRotationComponent.h) | [.cpp](Source/ChainBurst/Private/Components/Movement/CBCharacterRotationComponent.cpp) |
| `UCBCharacterAnimInstance` | **애니메이션**: 상태를 읽어 출발과 정지를 판정 | [.h](Source/ChainBurst/Public/AnimInstances/CBCharacterAnimInstance.h) | [.cpp](Source/ChainBurst/Private/AnimInstances/CBCharacterAnimInstance.cpp) |
| `UCBCharacterMovementData` | **데이터**: 상태별 속도, 가속, 회전 값을 한곳에 모음 | [.h](Source/ChainBurst/Public/DataAssets/Movement/CBCharacterMovementData.h) | [.cpp](Source/ChainBurst/Private/DataAssets/Movement/CBCharacterMovementData.cpp) |

구조 설명: [이동 시스템](Docs/SubReadme/04-locomotion-system.md) · [입력 시스템](Docs/SubReadme/05-input-system.md)

### 전투

| 클래스 | 역할 | 헤더 | 구현 |
|---|---|:---:|:---:|
| `UCBCombatComponent` | 무기 장착, 무기 판정, 서버의 적중 검증 | [.h](Source/ChainBurst/Public/Components/Combat/CBCombatComponent.h) | [.cpp](Source/ChainBurst/Private/Components/Combat/CBCombatComponent.cpp) |
| `ACBBaseWeapon` | 모든 무기의 부모. 소켓 부착과 판정에 쓸 위치 제공 | [.h](Source/ChainBurst/Public/Items/Weapons/CBBaseWeapon.h) | [.cpp](Source/ChainBurst/Private/Items/Weapons/CBBaseWeapon.cpp) |
| └&nbsp;`ACBBodyWeapon` | 발톱이나 이빨로 공격하는 맨손 몬스터의 무기 | [.h](Source/ChainBurst/Public/Items/Weapons/CBBodyWeapon.h) | [.cpp](Source/ChainBurst/Private/Items/Weapons/CBBodyWeapon.cpp) |
| `ACBProjectile` | 투사체. 비행은 컴퓨터마다 계산하고, 명중은 서버가 판정 | [.h](Source/ChainBurst/Public/Items/Projectiles/CBProjectile.h) | [.cpp](Source/ChainBurst/Private/Items/Projectiles/CBProjectile.cpp) |
| `UCBRootMotionModifier_ConstantSpeedWarp` | 돌진 이동. 시작할 때 정한 방향으로 일정하게 직진 | [.h](Source/ChainBurst/Public/MotionWarping/CBRootMotionModifier_ConstantSpeedWarp.h) | [.cpp](Source/ChainBurst/Private/MotionWarping/CBRootMotionModifier_ConstantSpeedWarp.cpp) |

구조 설명: [전투 시스템](Docs/SubReadme/06-combat-system.md)

### 온라인

| 클래스 | 역할 | 헤더 | 구현 |
|---|---|:---:|:---:|
| `UCBAuthSubsystem` | 온라인 로그인. EOS C SDK 호출과 콜백 처리 | [.h](Source/ChainBurst/Public/Core/CBAuthSubsystem.h) | [.cpp](Source/ChainBurst/Private/Core/CBAuthSubsystem.cpp) |
| `UCBSessionSubsystem` | 방 생성, 검색, 참가와 접속 실패 처리 | [.h](Source/ChainBurst/Public/Core/CBSessionSubsystem.h) | [.cpp](Source/ChainBurst/Private/Core/CBSessionSubsystem.cpp) |
| `ACBPlayerState` | 플레이어의 어빌리티 시스템을 소유. 고른 캐릭터와 의상을 다음 레벨로 넘김 | [.h](Source/ChainBurst/Public/PlayerState/CBPlayerState.h) | [.cpp](Source/ChainBurst/Private/PlayerState/CBPlayerState.cpp) |

구조 설명: [멀티플레이 구조](Docs/SubReadme/07-multiplayer-architecture.md) · [접속과 세션](Docs/Tech/Flow/Session.md)

### AI와 게임 진행

| 클래스 | 역할 | 헤더 | 구현 |
|---|---|:---:|:---:|
| `ACBAIController` | 적을 감지하고 점수를 매겨 타겟을 선택 | [.h](Source/ChainBurst/Public/Controllers/CBAIController.h) | [.cpp](Source/ChainBurst/Private/Controllers/CBAIController.cpp) |
| └&nbsp;`ACBOutlawController` | 보스 전용 타겟 규칙. 한 타겟에 집중하다가 조건이 맞으면 교체 | [.h](Source/ChainBurst/Public/Controllers/CBOutlawController.h) | [.cpp](Source/ChainBurst/Private/Controllers/CBOutlawController.cpp) |
| `ACBBossArena` | 보스 구역. 대기, 카운트다운, 전투, 클리어 단계를 서버에서 관리 | [.h](Source/ChainBurst/Public/Spawn/CBBossArena.h) | [.cpp](Source/ChainBurst/Private/Spawn/CBBossArena.cpp) |

구조 설명: [AI 전투](Docs/SubReadme/08-AI-combat.md) · [보스 구역](Docs/Tech/Gameplay/BossArena.md)

### 그 외 눈여겨볼 코드

| 코드 | 볼 만한 점 |
|---|---|
| [C SDK 콜백 처리](https://github.com/doyphy/chain-burst/blob/v0.24.3/Source/ChainBurst/Private/Core/CBAuthSubsystem.cpp#L172-L268) | 응답 전에 객체가 사라져도 안전하도록 약참조와 `TUniquePtr`로 수명 관리 |
| [클라이언트가 보낸 데이터 검증](https://github.com/doyphy/chain-burst/blob/v0.24.3/Source/ChainBurst/Private/Components/Combat/CBCombatComponent.cpp#L716-L791) | 받은 값을 믿지 않고 서버가 진영과 거리를 다시 확인 |
| [늦게 온 비동기 결과 버리기](https://github.com/doyphy/chain-burst/blob/v0.24.3/Source/ChainBurst/Private/Components/Mesh/CBModularMeshComponent.cpp#L216-L292) | 로드가 끝나는 순서가 뒤집혀도 마지막 요청만 적용 |
