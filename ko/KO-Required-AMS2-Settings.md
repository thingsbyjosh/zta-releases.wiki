# 필수 AMS2 설정

커리어가 돌아가려면 Automobilista 2 안쪽 설정 두 가지가 맞아야 합니다. Shared Memory, 그리고 창 모드입니다. 이 페이지의 나머지는 모드가 여러분 대신 게임에 써 넣는 레이스 설정과, 게임 쪽에서 그것을 덮어쓸 수 있는 요소를 다룹니다.

## Shared Memory

AMS2에서 **Options** → **System**을 열고 **Shared Memory**를 **Project CARS 2**로 설정하세요. 그런 다음 게임을 다시 시작합니다. 이 채널은 게임이 시작될 때만 열리므로, 재시작까지가 설정의 일부입니다.

모드는 그 채널로 여러분의 레이스를 지켜봅니다. 그것 없이는 세션이 시작되는 것도, 결승선을 넘는 것도 보지 못하므로 레이스가 채점되지 않습니다. 결과도, 상금도, XP도, 챔피언십 포인트도 없습니다. 달리기는 달립니다. 다만 아무것도 남지 않을 뿐입니다.

세 곳에서 알려 주고, 셋 다 같은 말을 합니다.

- 앱에서는 위쪽에 호박색 배너가 걸립니다. **Shared Memory disabled in AMS2**이고, 정확한 경로가 함께 적혀 있습니다. 앱은 실행 중인 AMS2에 연결된 뒤에야 이 사실을 알 수 있으므로, 배너는 연결 전이 아니라 연결 후에 나타납니다. **Dismiss**는 앱이 열려 있는 동안만 숨겨 주고, 설정을 켜기 전까지 계속 다시 나옵니다.
- 게임에서는 Start를 누르기 전에 화면 위쪽 알약 표시가 호박색으로 바뀝니다. **SHARED MEMORY OFF** — *This race will NOT be scored: the mod cannot see it start or finish.* 이 표시는 그 알약이 띄울 수 있는 다른 모든 메시지보다 우선합니다. 레이스 전체를 무의미하게 만드는 유일한 메시지이기 때문입니다.
- VR에서는 같은 경고가 헤드셋 안 패널에 호박색으로 뜨고, 아래에 경로가 붙습니다. *AMS2 > Options > System > Shared Memory = "Project CARS 2", then restart the game*.

설정을 마쳤는데도 레이스가 계속 채점되지 않는다면 **Settings**(설정) → **Support** → **View log**를 여세요. 찾아야 할 줄은, 커리어 레이스가 진행되는 동안 엔진이 몇 초 동안 Automobilista 2의 공유 메모리를 읽지 못해 그 레이스를 채점할 수 없다는 내용입니다. 그 줄은 로그를 보내 달라는 말로 끝나고, 실제로 그렇게 하는 것이 맞습니다. 설정은 이미 켜져 있고, 이 경우는 아직 원인을 쫓고 있는 문제입니다. 어디로 보낼지는 [버그 신고하기](KO-Reporting-A-Bug)에 있습니다.

## 전체 화면이 아니라 테두리 없는 창

AMS2는 테두리 없는 창 모드로 돌아야 합니다. 전체 화면도, 일반 창 모드도 아닙니다.

첫 실행 마법사가 **Step 3 of 5**의 **Display requirement**(화면 모드 조건)에서 확인합니다. *The app covers the game window in management mode, so AMS2 must run in borderless.* 이미 설정되어 있으면 초록색 **Borderless is enabled.**가 뜨고 단계는 끝납니다. 아니라면 **AMS2 is not in borderless mode.**와 버튼 두 개가 나옵니다.

- **Fix it for me**는 게임을 열지 않고 설정을 써 넣되, 먼저 게임의 화면 설정 파일(Automobilista 2 문서 폴더 안의 `graphicsconfigdx11.xml`)을 옆에 `.bak`으로 복사해 둡니다. AMS2는 닫혀 있어야 합니다. 게임이 실행 중이면 버튼이 흐려지고 호박색으로 **Close AMS2 first so I can edit the display config.**가 뜹니다.
- **Re-check**는 파일을 다시 읽습니다. 게임 자체의 화면 옵션에서 직접 설정하고 싶을 때 쓰는 버튼입니다.

그 단계가 초록이 되기 전까지 **Continue**는 꺼져 있습니다. 게임 찾기와 더불어, 마법사에서 건너뛸 수 없는 유일한 항목입니다.

이유는 이렇습니다. 관리 모드에서 앱은 게임 창을 덮고 있다가, Race를 누르면 물러납니다. 스스로 최소화하고 AMS2를 앞으로 보낸 뒤, 레이스가 끝나면 알아서 돌아옵니다. 그것이 **Settings** → **App preferences**의 **Auto-switch focus**(자동 초점 전환)입니다. 게임이 독점하고 있는 창은 덮을 수 없고, 초점을 깔끔하게 되돌려 줄 수도 없습니다. 이것을 잘못 맞췄을 때의 흔한 증상은 튕김이 아닙니다. 두 창 사이에서 초점이 깜빡이고, 게임으로 돌아간 지 몇 초 만에 포인터가 게임 밖으로 빠져나갑니다.

이 검사는 마법사에서 한 번만 실행됩니다. 몇 달 뒤에 AMS2를 다시 전체 화면으로 바꾸더라도 앱은 아무 말도 하지 않습니다. 포인터를 보고 알게 됩니다.

전체 화면 모드는 없고, 이 요구 조건을 끄는 방법도 없습니다. 게임 창을 덮는 것과 초점을 되돌려 주는 것 모두 여기에 기대고 있습니다.

앱이 하지 않는 일은 운전하는 동안 게임 위에 얹혀 있는 것입니다. 기본값인 **Auto-switch focus** **Automatic**에서는 레이스가 시작되는 순간부터 AMS2가 메뉴로 돌아올 때까지 최소화되어 있습니다. **Manual**에서는, 그리고 **VR overlay panel**을 켠 VR에서는 창을 여러분에게 맡기고 오른쪽 위에 조작 버튼을 둡니다.

## 모드가 Custom Race에 하는 일

여러분이 시작하는 모든 레이스는 AMS2 자체의 Custom Race에 기록됩니다. 앱이 게임 메뉴를 훑으며 그 화면을 채웁니다.

그 과정을 눈으로 보게 됩니다. 먼저 **Hands off for a few seconds**가 뜹니다. *We're about to walk through Automobilista 2's menus and write your race into Custom Race. The game can't tell our clicks from yours while that happens, so give us a few seconds.* 그리고 함께 붙는 규칙은 이렇습니다. *Don't touch the mouse, keyboard or wheel until you see ALL SET on screen. One click of yours lands in the same menu and undoes what we just wrote.*

그다음 게임은 무엇이 들어가는지 나열하면서 **Setting up your race…**를 띄웁니다. **RACE**, **RIVALS**, **AI DIFFICULTY**, **WEATHER**, **START TIME**, **START**, **PIT RULES**, **PRACTICE / QUALI** 입니다. **Inherited**(그대로 두기)로 설정한 항목도 값이 **Your setup**으로 함께 나열되므로, 일부러 건드리지 않았다는 것을 눈으로 확인할 수 있습니다. 그 덮개가 걷히면 알약 표시가 결과를 알려 줍니다.

- **ALL SET** — *Your race is configured. Some of it will not show here until the race loads, so do not worry if something looks wrong: leave it and hit Start.* 이 말은 그대로 받아들이세요. 몇몇 값은 레이스가 로딩되기 전까지 Custom Race 화면에 나타나지 않으며, 그것을 손으로 고치는 것이 멀쩡했던 레이스를 망치는 방법입니다.
- **CHECK THE SETUP** — *We could not apply everything. Check this before hitting Start:* 뒤에 반영되지 않은 항목 그룹이 따라붙습니다. 이름은 덮개에 나오던 것과 같고, 여기에 덮개에는 절대 나오지 않는 둘이 추가됩니다. 설정이 아니기 때문인데, **CAR**와 **TRACK**입니다. 이 줄에 둘 중 하나가 있다면 지금 걸린 레이스는 캘린더가 말하는 레이스가 아닙니다.

**Settings** → **Race setup**의 **Auto race multipliers**에는 **Tyre wear**(타이어 마모)와 **Fuel usage**(연료 소모) 줄이 있고, 각각 **On** 또는 **Inherited**입니다. Off는 없습니다. **On**은 짧은 레이스에서 마모와 연료 소모를 높여 전략이 여전히 의미를 갖게 하고, 풀 디스턴스는 그대로 둡니다. **Inherited**는 아무것도 쓰지 않으므로 여러분의 Custom Race 값이 그대로 적용됩니다. 두 줄 모두 같은 문장으로 끝납니다. *Either way your global setting is restored after each race.*

한 가지만 덧붙이면, 다음에 온라인으로 갈 계획이라면 앱을 닫고 게임을 먼저 다시 시작하세요.

## 프리셋, 그리고 Inherited가 실제로 물려받는 것

레이스 설정을 모드 대신 결정할 수 있는 것이 둘 있는데, 둘 다 모드가 오작동하는 것처럼 보입니다.

**게임 자체의 프리셋.** 프리셋은 트랙 목록을 걸러 내고 자기 규칙을 Custom Race에 써 넣습니다. 우리가 쓰는 바로 그 화면입니다. 게임에서 알아보기는 쉽습니다. 프리셋이 활성화되어 있으면 트랙 화면의 개최지 목록이 짧고, 트랙 사진 아래 서킷 선택 버튼 옆에 버튼이 두 개 더 붙습니다. 하나는 프리셋의 기본 트랙을 적용하고, 다른 하나는 프리셋 필터를 끕니다. 앱에서 레이스를 시작하기 전에 그 필터를 끄세요. 고르지도 않은 규칙이나 트랙으로 레이스가 뜬다면 여기부터 확인할 일입니다.

**Inherited 항목.** **Settings** → **Race setup**의 **Auto or Inherited** 블록이 항목마다 누가 주도권을 갖는지 정합니다. *Per field: Auto = the career sets it for you; Inherited = we leave it alone and your own Custom Race setup applies.* 항목은 **Start time**, **Time progression**, **Start type**, **Pit rules**, **AI difficulty**, **Practice & qualifying**입니다. 블록 아래 주석이 사람들이 잘 건너뛰는 부분입니다. *Applies to calendar races. The calibration race, contract trials and special events always use their own setup. Inherited means the game keeps whatever that field was last set to in Custom Race.* 그 마지막 문장에는 지난번에 프리셋을 썼을 때 남겨 둔 값도 포함됩니다. 프리셋과 Inherited 항목 몇 개가 겹치면, 레이스가 남의 규칙으로 나옵니다.

한 항목에는 예외가 따로 있습니다. **AI difficulty**를 **Inherited**로 두면 AI 강도가 게임으로 넘어가지만, 딱 한 종류의 레이스만은 예외입니다. *Gate qualifiers still force maximum AI* — **SUPERLICENSE TEST** 배지가 붙은 라운드이고, 무엇으로 설정하든 최대치로 달립니다.

날씨는 그 블록에 없습니다. 같은 화면의 **Weather** 항목에 자체 설정이 있습니다. **Weather source**에서 **Inherited**는 Custom Race에 설정된 값을 그대로 두고, **Random**은 게임이 굴리게 하며, **Your picks**는 여러분이 체크한 날씨로 흐름을 구성합니다.

## 세이프티 카

**Settings** → **Race setup**의 **Auto race multipliers** 블록 안에 **Safety car / Full Course Yellow**가 있고 **On**, **Off**, **Inherited** 중에서 고릅니다. 기본값은 **On**입니다.

**On**은 앱이 시작하는 모든 레이스에 이 규칙을 강제로 켭니다. 트랙 위에서 사고가 나면 풀코스 옐로가 나올 수 있습니다. 준비되어 있다는 것과 반드시 나온다는 것은 다릅니다. 사고가 그럴 만한지는 여전히 게임이 판단하므로, 깨끗한 오후에는 그냥 한 번도 나오지 않습니다. **Off**는 어디서나 강제로 끕니다. **Inherited**는 이 규칙을 아예 쓰지 않으므로 여러분의 Custom Race에 있는 값이 그대로 돌아가는데, 프리셋도 여기서는 여러분의 값으로 칩니다.

그러니 모든 레이스에서 세이프티 카를 쓸 수 있게 하고 싶다면 **On** 하나로 끝이고, 게임 안에서는 아무것도 건드릴 필요가 없습니다. 한 번도 못 봤다면 그 줄부터 읽으세요. **Inherited**에서는 모드가 아예 요청조차 하지 않습니다.

## VR 실행은 다른 화면 설정을 읽습니다

테두리 없는 창은 평면 화면 쪽 설정입니다. 마법사가 읽고 쓰는 것은 게임이 데스크톱 창에 쓰는 화면 설정뿐이고, 손대는 것도 그것뿐입니다. **SteamVR**로, **Oculus VR**로, 또는 **Choose in Steam**을 통해 AMS2의 OpenXR 모드로 실행하면, 게임은 자체 VR 화면 설정으로 창을 구성하는데 앱은 그것을 읽지도 고치지도 않습니다. 마법사의 초록색 체크가 그 창에 대한 보증은 아닙니다.

이것이 문제가 되는 이유는 레이스가 만들어지는 방식 때문입니다. 모드는 데스크톱 창에서 게임 메뉴를 조작합니다. 그 창이 최소화되어 있거나, 다른 것에 가려져 있거나, 아예 그려지지 않으면 입력이 절반만 들어갑니다. 그 결과가 항목 목록이 붙은 **CHECK THE SETUP**이거나, 차나 트랙이 잘못된 레이스로 나타납니다. 설정이 진행되는 동안 AMS2 데스크톱 미러를 화면에 띄워 두고, **ALL SET**이 뜰 때까지 아무것도 건드리지 마세요.

Shared Memory는 VR에서도 요구 조건이 똑같고, 그에 대한 경고는 헤드셋 안 패널에 나타납니다.

## 모드가 게임 안에 아무것도 그리지 못할 때

덮개도 알약도 전혀 나타나지 않는다면 — **Setting up your race…**도, **ALL SET**도 없다면 — 다른 무언가가 게임 렌더러에 걸려 있어서 게임 내 오버레이가 그려지지 못하는 것입니다.

NVIDIA의 Smooth Motion이 알려진 사례입니다. NVIDIA App에서 **Graphics** → **Automobilista 2** → **Smooth Motion**을 끄고 게임을 다시 시작하세요. DirectX에 후킹하는 캡처·스트리밍 오버레이도 같은 일을 일으킬 수 있습니다.

어느 프로그램인지 추측할 필요는 없습니다. **Settings** → **Support** → **View log**에 이름이 적혀 있습니다.

## AMS2 재시작이 필요한 경우

- Shared Memory를 켰을 때.
- 테두리 없는 창 수정. 게임을 닫은 상태에서 기록되기 때문입니다.
- Smooth Motion을 껐을 때.
- **Settings** → **Performance**의 **Most cars on track**을 바꿨을 때. *New limit saved. AMS2 reads it when it starts — if the game is open right now, restart it to race with this limit.*
- **The grids on track are out of date** 배너. 게임이 실행 중인 동안 드라이버들이 자리를 옮겼는데, AMS2는 그리드를 실행할 때만 읽습니다. 배너에 대신 처리해 주는 **Restart AMS2 now** 버튼이 있습니다.

## 뭔가 이상해 보인다면

- **"레이스를 끝냈는데 집계가 안 됐습니다"** - Shared Memory입니다. Start를 누르기 전에 게임 안의 알약에 **SHARED MEMORY OFF**가 떠 있었을 것입니다. AMS2에서 설정하고 게임을 다시 시작하세요.
- **"알약에 CHECK THE SETUP이 떴습니다"** - 알약의 아래쪽 줄을 읽으세요. 반영되지 않은 그룹의 이름이 적혀 있습니다. Custom Race에 켜져 있는 프리셋, 그리고 VR에서는 화면에 떠 있지 않은 데스크톱 창이 흔한 두 가지 이유입니다.
- **"몇 초만 지나면 마우스가 게임 창 밖으로 빠져나갑니다"** - AMS2가 테두리 없는 창이 아닙니다.
- **"마법사가 다음으로 넘어가게 해 주지 않습니다"** - **Display requirement**가 초록이 아닙니다. AMS2를 닫고 **Fix it for me**를 누르면 그 자리에서 초록이 됩니다. **Re-check**는 게임 안에서 직접 설정했을 때 쓰는 버튼입니다.
- **"고르지도 않은 트랙이나 규칙으로 레이스가 시작됐습니다"** - 게임에 프리셋 필터가 켜져 있거나, **Settings** → **Race setup**에서 그 항목이 **Inherited**로 되어 있습니다.
- **"세이프티 카를 한 번도 못 봤습니다"** - **Safety car / Full Course Yellow**를 확인하세요. **Inherited**에서는 게임 자체 값이 결정합니다. **On**은 모든 레이스에 준비시키지만, 사고가 그럴 만한지는 여전히 게임이 판단합니다.
- **"게임 안에 아무것도 안 뜹니다. 덮개도 알약도요"** - 무언가가 렌더러를 감싸고 있습니다. **Settings** → **Support** → **View log**에 이름이 있습니다.
- **"테두리 없는 창으로 설정했는데 VR에서는 여전히 전체 화면으로 열립니다"** - VR 실행은 자체 화면 설정을 읽고, 마법사는 그것을 건드리지 않습니다.
- **"전체 화면보다 테두리 없는 창이 프레임을 깎아먹습니다"** - 테두리 없는 창은 필수이고 전체 화면 모드는 없습니다. **Automatic**에서는 레이스 내내 앱이 최소화되어 있으므로, 운전하는 동안 게임 위에 그리지 않습니다. 여러분이 쓸 수 있는 조절 수단은 **Settings** → **Performance** → **Most cars on track**입니다.

## 함께 보기

- [설치](KO-Installing)
- [AMS2와 연결하기](KO-Linking-With-AMS2)
- [레이스 전 화면](KO-Pre-Race)
- [버그 신고하기](KO-Reporting-A-Bug)
- [Settings](KO-Settings)
- [날씨와 레이스 포맷](KO-Weather-And-Race-Format)
- [VR로 플레이하기](KO-Playing-In-VR)
- [VR 문제 해결](KO-VR-Troubleshooting)
- [문제 해결](KO-Troubleshooting)
- [알려진 한계](KO-Known-Limitations)

---

[English](Required-AMS2-Settings) · [Español](ES-Required-AMS2-Settings) · [Português](PT-Required-AMS2-Settings) · [Italiano](IT-Required-AMS2-Settings) · [Deutsch](DE-Required-AMS2-Settings) · [Français](FR-Required-AMS2-Settings) · [Русский](RU-Required-AMS2-Settings) · **한국어**

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
