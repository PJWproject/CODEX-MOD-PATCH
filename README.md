# CODEX-MOD-PATCH
Community fixes and improvements for CODEX for civ BE


# CODEX v7 Community Patch

Unofficial bug-fix patch for **CODEX v7** by **Ryika**, made for *Sid Meier's Civilization: Beyond Earth – Rising Tide*.

Fixes various bugs, crashes, UI problems, and incorrect descriptions while keeping the original CODEX gameplay as intact as possible.

**Requires the original CODEX v7 mod. Only modified files are included, not the full mod.**

- [Download Patch (GitHub Releases)](https://github.com/PJWproject/CODEX-MOD-PATCH/releases)
- [Original CODEX Mod (Steam Workshop)](https://steamcommunity.com/sharedfiles/filedetails/?id=780912351)

## Installation

1. Install the original CODEX v7 from Steam Workshop. Rising Tide is required.

2. Go to:

   `Documents\My Games\Sid Meier's Civilization Beyond Earth\MODS\[COLOR_CYAA][COLOR_CYAN]Codex[ENDCOLOR][ENDCOLOR] (v 7)`

3. Download and extract the patch, then find this folder:

   `[COLOR_CYAA][COLOR_CYAN]Codex[ENDCOLOR][ENDCOLOR] (v 7)`

4. Copy everything **inside** that folder into the original CODEX folder from Step 2. Overwrite existing files.

5. Launch the game and enable CODEX normally. No need to activate it, exit with ESC, and activate it again like the original version.

## What's Changed?

- **Stability:** Fixed several initialization, loading, and restart issues.
- **Map Generation:** Fixed problems with map settings, resource placement, resource quantities, and alien spawning.
- **City & Production:** Fixed production UI bugs and building availability checks.
- **Units & Actions:** Fixed missing or incorrect unit actions, icons, and confirmation popups.
- **Quests & Natural Wonders:** Fixed several Marvel quest issues, including objectives, actions, and resource icons.
- **Interface:** Fixed various tech tree bugs, tooltips, affinity descriptions, and UI errors.
- **Events:** Fixed some temporary effects not expiring properly or being applied more than intended.
- **Descriptions:** Corrected English text that didn't match the actual game mechanics.
- **Debug Logs:** Removed unnecessary debug spam while keeping important error warnings.

## Known Issues

Not everything is completely fixed yet.

- Map-loading CTDs can still happen occasionally.
- Marvel quests may still have issues, especially with save/load behavior.
- Moonbase, Nebula, and some late-game content haven't been fully tested.
- Compatibility with other mods is unknown.
- Some bugs come from the base game itself, not CODEX.

## Error Logs & Bug Reports

If something breaks, check `Lua.log` here:

`Documents\My Games\Sid Meier's Civilization Beyond Earth\Logs\Lua.log`

**Found a bug?**

1. Copy `Lua.log` before restarting the game. The old log might get overwritten.
2. If there's no log, try setting `LoggingEnabled = 1` in the game's `config.ini`, then reproduce the issue.
3. Report it on [GitHub Issues](https://github.com/PJWproject/CODEX-MOD-PATCH/issues).

Please include:
- Patch version
- What happened and which turn it happened on
- How to reproduce it, if possible
- Screenshots, if available
- `Lua.log`

For crashes or database-related issues, other files in the `Logs` folder might also help.

Some crashes won't leave a Lua error. Also, check for personal information before uploading logs.

---

# 한국어 안내

## CODEX v7 비공식 수정 및 한국어 패치

*Civilization: Beyond Earth – Rising Tide*의 **CODEX v7** 모드를 위한 비공식 수정 패치임.

원작자는 **Ryika**.

기존 CODEX의 게임플레이를 최대한 유지하면서 각종 버그, CTD, UI 오류, 잘못된 설명 등을 수정함. 한국어 번역도 제공함.

**원본 CODEX v7 모드가 반드시 필요함. 여기서는 수정된 파일만 배포하고 원본 모드 전체는 포함하지 않음.**

- [패치 다운로드 (GitHub Releases)](https://github.com/PJWproject/CODEX-MOD-PATCH/releases)
- [CODEX 원본 모드 (Steam Workshop)](https://steamcommunity.com/sharedfiles/filedetails/?id=780912351)

## 설치 방법

1. Steam Workshop에서 원본 CODEX v7 설치. Rising Tide 확장팩 필요함.

2. 다음 경로로 이동.

   `Documents\My Games\Sid Meier's Civilization Beyond Earth\MODS\[COLOR_CYAA][COLOR_CYAN]Codex[ENDCOLOR][ENDCOLOR] (v 7)`

3. 수정 패치를 다운로드하고 압축을 푼 다음, 아래 폴더를 찾으면 됨.

   `[COLOR_CYAA][COLOR_CYAN]Codex[ENDCOLOR][ENDCOLOR] (v 7)`

4. 해당 폴더 **안의 내용물 전체**를 2번의 기존 CODEX 폴더에 복붙. 중복 파일은 모두 덮어쓰면 됨.

5. 게임 실행 후 모드 메뉴에서 CODEX 활성화. 기존처럼 모드 활성화 → ESC로 나가기 → 다시 활성화하는 과정은 더 이상 필요 없음.

6. **한국어 패치 (선택):** 게임 종료 후 `KR TRANSLATION` 폴더 안의 내용물을 기존 CODEX 폴더에 덮어쓰면 됨. 이후 게임 다시 실행.

## 주요 수정 사항

- **안정성:** 게임 초기화, 로딩, 재시작 관련 오류 수정
- **맵 생성:** 지도 설정, 자원 배치와 수량, 외계 생물 생성 관련 오류 수정
- **도시 및 생산:** 생산 화면 오류와 건물 건설 조건 처리 수정
- **유닛:** 유닛 행동 명령, 아이콘 누락, 확인 팝업 등 수정
- **퀘스트:** 자연의 신비(Marvel) 퀘스트의 목표, 행동 처리, 자원 아이콘 등 수정
- **UI:** 기술 트리, 툴팁, 친화력 설명 및 기타 화면 오류 수정
- **이벤트:** 기간제 효과가 제대로 종료되지 않거나 중복 적용되는 문제 수정
- **번역:** 실제 게임 효과와 맞지 않는 영어 설명 수정 및 한국어 번역 개선
- **디버그 로그:** 불필요한 디버그 메시지는 제거하고 중요한 오류 경고는 유지

## 알려진 문제

아직 모든 문제가 해결된 건 아님.

- 맵 로딩 중 간헐적으로 CTD가 발생할 수 있음.
- 자연의 신비 퀘스트는 저장 및 불러오기 과정에서 문제가 남아 있을 수 있음.
- Moonbase, Nebula 등 일부 후반 콘텐츠는 테스트가 부족함.
- 다른 모드와의 호환성은 확인되지 않음.
- 일부 버그는 CODEX가 아니라 원본 게임 자체에서 발생하는 문제임.

## 오류 로그 및 제보

게임 중 문제가 발생하면 아래 위치의 `Lua.log`를 확인하면 됨.

`Documents\My Games\Sid Meier's Civilization Beyond Earth\Logs\Lua.log`

**오류 제보 방법**

1. 게임을 다시 실행하기 전에 `Lua.log`부터 복사해 두는 걸 권장함. 재실행하면 기존 로그가 덮어써질 수 있음.
2. 로그가 없다면 게임의 `config.ini`에서 `LoggingEnabled = 1`로 설정하고 문제를 다시 재현해 보면 됨.
3. [GitHub Issues](https://github.com/PJWproject/CODEX-MOD-PATCH/issues)에 오류 제보 가능.

**제보할 때 있으면 좋은 것들:**

- 사용한 패치 버전
- 어떤 문제가 발생했는지, 몇 턴에서 발생했는지
- 오류 재현 방법
- 스크린샷 (있다면)
- `Lua.log` 파일

CTD나 데이터베이스 관련 오류라면 `Logs` 폴더의 다른 파일들도 도움이 될 수 있음.

일부 CTD는 로그 자체가 남지 않을 수 있음. 로그를 올리기 전에는 개인 정보가 포함되어 있는지 확인 바람.

---

## Credits / 제작자 정보

**Original CODEX Author:** Ryika  
**Patch Development & Maintenance:** PJWproject

Unofficial community patch. Not affiliated with the original CODEX author.

All original CODEX content belongs to its respective creators. If the original author or relevant rights holders have concerns about this project, the affected files can be taken down upon request.

원본 CODEX의 권리는 원작자에게 있음. 이 프로젝트는 별도로 진행한 비공식 수정 작업이며, 원작자 또는 관련 권리자의 요청이 있을 경우 배포를 중단할 수 있음.

---

# Optional Personal Balance Patch

A small optional balance patch for anyone who wants to use it.

**Install the main patch first.** These changes are not included in the standard bug-fix patch.

## Changes

### Alien Hostility
- Attacking or killing regular LEACH units no longer increases global alien hostility.
- Hatched giant aliens are not affected by this change.

### Policy Bonuses
- The modified policy gives +6 Food and +6 Production to every city.
- Works for both existing and newly founded cities.

### Building Production Costs
- Removes the extra production cost based on city count for regular buildings, regular wonders, and artifact-unlocked wonders.
- National Wonders keep their original cost rules.

## Installation

1. Install the main patch first.
2. Download and extract the Personal Balance Patch.
3. Copy the contents into the existing CODEX folder.
4. Overwrite matching files.

---

# 개인 밸런스 패치 (선택)

개인적으로 조정한 밸런스 패치임.

**기본 수정 패치를 먼저 설치해야 함.** 일반 수정판에는 아래 변경 사항이 포함되어 있지 않음.

## 변경 사항

### 외계인 적대도
- 일반 LEACH 유닛을 공격하거나 처치해도 전체 외계인 적대도가 증가하지 않음.
- 부화한 거대 외계인은 해당 변경에서 제외됨.

### 정책 보너스
- 수정된 정책 채택 시 모든 도시에 식량 +6, 생산력 +6 제공.
- 기존 도시와 새로 건설하는 도시 모두 적용됨.

### 건물 생산 비용
- 도시 수에 따라 일반 건물, 일반 불가사의, 유물 해금 불가사의의 생산 비용이 증가하는 규칙 제거.
- 국가 불가사의는 기존 규칙 유지.

## 설치 방법

1. 일반 수정 패치 먼저 설치.
2. 개인 밸런스 패치 다운로드 후 압축 해제.
3. 패치 내용물을 기존 CODEX 폴더에 복붙.
4. 중복 파일은 모두 덮어쓰면 됨.
