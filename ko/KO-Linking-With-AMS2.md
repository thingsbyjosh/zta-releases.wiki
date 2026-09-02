# AMS2와 연결하기

Zero to Apex는 Automobilista 2 안에서 돌아갑니다. 둘이 연결되기 전까지는 **Play** 화면 말고는 아무것도 없습니다. 탭도 없고 커리어도 없습니다. 연결은 앱이 매번 직접, **Play** 버튼에서 만듭니다.

## 게임은 앱이 시작해야 합니다

**Play**를 누르면 버튼이 진행 상황을 차례로 보고합니다. **Launching AMS2…**, **Waiting for AMS2…**, **Linking with AMS2…**, **Connecting…** 입니다. 그 말들 뒤에서 앱은 오버레이 파일을 Automobilista 2 폴더에 넣고, Steam을 통해 게임을 시작하고, 게임이 나타나기를 기다린 다음, 플레이하는 내내 게임과 대화를 이어 갑니다.

순서가 전부입니다. 앱이 게임을 다시 시작해야 할 때 스스로 그렇게 말합니다. **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** 이미 실행 중인 게임에는 나중에 붙을 수 없습니다. 다른 길은 없습니다.

버튼 아래의 **Game launch mode**(실행 모드)가 게임을 어떻게 띄울지 정합니다. **Flat** 또는 **VR**입니다. **VR**을 고르면 그 아래에 런타임 목록 — **SteamVR**, **Oculus VR**, **Choose in Steam** — 과 헤드셋 패널 설정이 함께 열립니다.

## 직접 AMS2를 켜면 연결되지 않고, 그것을 바꾸는 설정도 없습니다

그 파일은 `dinput8.dll`이고, 게임 실행 파일 옆에 놓입니다. **Play**를 누르면 앱이 거기 복사하고, 앱을 닫을 때 다시 빼냅니다. 앱이 정상 종료되지 않고 강제로 죽었다면 남아 있던 사본은 다음번에 앱을 열 때 정리됩니다. 그 파일이 없는 상태에서 Steam이나 바탕화면 바로가기, 게임 폴더에서 Automobilista 2를 켜면 순정 AMS2입니다. 커리어도, 내 그리드도, 기록되는 결과도 없습니다. 어떤 설정으로도 이것을 바꿀 수 없습니다. 언제나 **Play**를 거치세요.

이 뒷정리에는 알아 둘 만한 부수 효과가 둘 있습니다. 다른 모드가 넣어 둔 여러분 자신의 `dinput8.dll`이 이미 있었다면, 우리 파일이 들어가기 전에 옆으로 치웠다가 우리 파일이 빠질 때 되돌려 놓습니다. 그래서 둘이 서로를 덮어쓰는 일은 없습니다. 그리고 Windows는 게임이 아직 열어 둔 파일을 앱이 지우도록 두지 않으므로, AMS2가 실행 중인 채로 앱을 닫으면 앱은 게임이 종료되기를 먼저 기다립니다. 그 대기는 약 30초 뒤에 끝납니다. 게임이 그보다 오래 남아 있으면 파일은 다음번에 앱을 열 때까지 그대로 있고, 그 사이에 AMS2를 직접 켜면 모드는 로드되지만 대화할 앱이 없는 상태가 됩니다.

앱이 자기가 시작하지 않은 게임에 일부러 붙는 경우가 하나 있습니다. AMS2를 켜 둔 채 앱만 닫으면 모드는 여전히 게임 안에 로드된 상태이므로, 앱을 다시 열면 곧바로 그 게임에 연결됩니다. 버튼 아래 문구 **Start AMS2 or press Play to link up.**이 말하는 것은 그 경우뿐입니다. 게임 폴더가 깨끗한 상태에서 처음부터 시작한다면, AMS2를 직접 켜도 아무것도 연결되지 않습니다.

## Play 화면의 상태별 의미

| 화면에 뜨는 말 | 무슨 상황인가 | 할 일 |
|---|---|---|
| **Play** | 이번 세션에서 아직 아무것도 연결되지 않았습니다. | 커리어 슬롯을 고른 뒤 누르세요. |
| **Launching AMS2…** → **Waiting for AMS2…** → **Linking with AMS2…** → **Connecting…** | 정상적인 진행입니다. | 기다리세요. 첫 실행에서는 끝날 때까지 버튼이 흐리게 남습니다. |
| **Reconnect** | 연결되어 있다가 끊어졌습니다. | 누르세요. 게임이 사라졌다면 다시 띄웁니다. |
| **AMS2 has closed. Press Reconnect to launch it again.** | 게임 프로세스가 더 이상 없습니다. | **Reconnect**를 누르세요. |
| **AMS2 is running but not linked to the app.** | 게임은 살아 있지만 아직 응답이 없습니다. | 아무것도 누르기 전에 다음 문단을 읽으세요. |
| **AMS2 didn't start in time.** | 대기 시간 안에 게임이 나타나지 않았습니다. | 아래를 보세요. 최종 결론이 아닙니다. |

**not linked** 상태는 조심해서 다뤄야 합니다. 지극히 정상적인 실행 중에도 나타나기 때문입니다. 앱은 게임 프로세스가 나타난 뒤 약 10초 동안 응답이 없으면 연결되지 않은 것으로 판단하는데, Automobilista 2가 메인 메뉴에 도달하기까지는 그보다 훨씬 오래 걸립니다. 게임이 아직 로딩 화면에 있는 동안 이 문구를 보는 것은 아무 문제가 아닙니다. 그냥 두세요. 게임이 응답하는 순간 화면이 알아서 앱으로 바뀝니다. AMS2가 자기 메인 메뉴에 한참 머물러 있는데도 그렇다면 그때 진짜로 여기세요.

그 메시지는 아직도 *Press Link to attach*로 끝납니다. Link 버튼은 이제 없습니다. 그 아래 버튼은 **Restart AMS2**이고, 누르는 것은 일부러 두 단계로 되어 있습니다. 첫 번째로 누르면 설명만 나옵니다. **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** 그리고 버튼이 **Yes, close and restart**로 바뀝니다. 그 두 번째를 누르기 전까지 아무것도 닫히지 않습니다.

## "AMS2 didn't start in time"

앱은 게임이 나타날 때까지 약 2분을 준 뒤 이 말을 합니다. 게임이 아예 나타나지 않았다는 뜻이므로 모드 자신의 파일 문제는 아닙니다. 보안 프로그램이 그 파일을 붙잡고 있는 경우라면 앱은 더 앞에서, **Launching AMS2…** 상태에서 멈추고 게임에 시작을 요청조차 하지 않습니다. 흔한 원인은 모두 Steam 쪽입니다.

- Steam이 게임을 업데이트하고 있거나 셰이더를 빌드하고 있습니다. AMS2 패치 직후 첫 실행이 느린 쪽입니다.
- 실행 모드가 **Choose in Steam**이라 Steam이 자체 실행 선택창을 열어 두고 답을 기다리고 있습니다. 앱이 대신 답해 줄 수는 없습니다.
- 앱이 계속 세는 동안 Steam에서 실행이 취소되었거나 닫혔습니다.
- 게임이 느린 디스크에 있고 차가운 상태에서 시작하는 중입니다.

이 메시지는 시도의 끝이 아닙니다. 앱은 메시지가 뜬 뒤에도 계속 듣고 있으므로, AMS2가 아직 로딩 중이라면 아무것도 하지 마세요. 게임이 마침내 응답하면 앱이 알아서 열립니다.

재촉하려고 **Play**를 다시 누르지 마세요. AMS2가 이미 실행 중인 상태에서 **Play**는 게임을 닫고 처음부터 다시 시작합니다. 게다가 이 상황에서는 묻지도 않고 그렇게 합니다. 확인 절차는 **not linked** 상태에만 있기 때문입니다. 이미 치른 로딩 시간을 그냥 버리게 됩니다.

## 느린 것이 아니라 막힌 경우

게임이 열리기도 전에 실행을 멈추게 하는 것이 둘 있는데, 생김새가 전혀 다릅니다.

첫 번째는 메시지가 없습니다. 앱은 무엇을 시작하기 전에 `dinput8.dll`을 게임 폴더에 넣어야 하는데, 그 단계가 실패하면 버튼은 **Launching AMS2…**에 머물고 Steam은 호출되지 않습니다. 화면에서 달라지는 것이 없으므로, Steam 창도 없이 버튼이 1분째 **Launching AMS2…**라고 적혀 있는 것이 바로 그 증상입니다. 보안 프로그램이 그 파일을 격리한 것이 흔한 원인입니다. 앱을 다시 시작한 뒤, Windows 보안의 바이러스 및 위협 방지 아래 보호 기록에서 우리 파일이 격리되었는지 확인하세요. 격리되었다면 공식 릴리스에서 다시 설치하고 해당 파일을 보안 업체에 오탐으로 신고하세요. 다른 원인은 재시작을 확인한 뒤에도 AMS2가 닫히지 않는 경우입니다. 게임이 붙잡고 있는 파일을 앱이 덮어쓸 수 없기 때문에, 약 15초를 기다린 뒤 거기서 멈춥니다. Windows에서 게임을 닫고 **Play**를 다시 누르세요. 어느 쪽이든 실패 내역은 지원 로그에 기록됩니다.

두 번째는 패널입니다. **AMS2 version not supported**는 호환성 관문이고, 커리어 슬롯과 버튼을 통째로 대신하면서 게임에 손대기 전에 실행을 멈춥니다. *Running on an unvalidated build can crash the game.* 여러분의 버전과 이 빌드가 검증된 버전을 함께 알려 주고, **Check for a mod update** — AMS2 패치 뒤에는 보통 모드 업데이트가 따라오므로 대개는 이쪽이 정답입니다 — 또는 그대로 실행하는 **Continue anyway (at your own risk)** 를 제시합니다.

그 위험을 감수했는데 모드가 모르는 빌드였다면, 모든 것이 읽히기는 하지만 아무것도 실행할 수 없는 상태로 앱에 들어가게 됩니다. **Hub**(요약 화면)의 **Session** 패널이 전부 말해 줍니다. **Safe mode: this AMS2 build is not supported; game actions are disabled.** 이 문구는 Play 화면에는 절대 뜨지 않습니다. 그때는 이미 앱 안에 들어와 있기 때문입니다.

## 연결된 뒤에는

위쪽에 탭과 잔액과 이름이 나타납니다. **Hub**의 **Session** 패널에는 **Connected** 칩과 **AMS2 is running and attached. Switch to the game window to drive.**라는 줄이 뜹니다.

AMS2가 메인 메뉴에 도달하면 앱이 마지막에 쓰던 창 모드 그대로 앞으로 나옵니다. **Settings**(설정)의 **App preferences** 아래 **Auto-switch focus**(자동 초점 전환)가 **Automatic**일 때의 동작입니다. **Manual**로 바꾸면 창은 직접 다룹니다. 헤드셋 패널을 켠 VR에서는 앱이 일부러 초점을 빼앗지 않습니다. 그 환경에서 게임의 초점을 뺏으면 로딩이 멈출 수 있기 때문입니다.

위쪽 바에 라벨이 잘못된 것이 하나 있습니다. 이름 아래에 **REP**와 네 자리 숫자가 있는데, 그 숫자는 평판 점수가 아니라 **레이팅**입니다. **Hub**의 **Rating** 패널에 나오는 값과 같은 수치이므로 둘을 나란히 놓고 확인할 수 있습니다. 라벨이 잘못된 자리에 붙어 있고 앞으로 고칩니다. 그때까지는 그 구석을 레이팅으로 읽으세요. 평판 점수는 **Market**의 **REPUTATION** 아래에 있는 두세 자리 숫자입니다.

연결된 뒤 위쪽에 뜰 수 있는 배너가 둘 있는데, 둘 다 커리어가 아니라 연결에 관한 것입니다. **Shared Memory disabled in AMS2**는 모드가 결과를 아예 읽을 수 없다는 뜻이고, 정확한 해결 방법이 함께 적혀 있습니다. **The grids on track are out of date**는 게임이 시작된 뒤 드라이버들이 자리를 옮겼다는 뜻입니다. AMS2는 그리드를 실행할 때만 읽으므로, 배너에는 게임을 닫고 다시 띄워 주는 **Restart AMS2 now**와, 예전 라인업으로 달리겠다면 **Dismiss**가 있습니다.

게임이 열려 있는 상태에서 앱을 닫으면 **Close AMS2 too?**라고 물으며 **Close both**, **App only**, **Cancel** 중에서 고르게 합니다.

## 뭔가 이상해 보인다면

- **"AMS2가 실행 중이지만 연결되지 않았다고 하는데 게임은 아직 로딩 화면입니다"** - 앱이 아직 게임의 응답을 듣지 못한 것입니다. AMS2가 실제로 메인 메뉴에 도달할 때까지는 그 말을 믿지 말고, 그 사이에 **Restart AMS2**를 누르지 마세요.
- **"Link를 누르라는데 Link 버튼이 없습니다"** - 문구가 오래된 것입니다. 그 줄 아래 버튼은 **Restart AMS2**이고, 무엇을 닫기 전에 확인을 받습니다.
- **"Steam에서 게임을 켰는데 앱이 끝내 연결되지 않았습니다"** - 게임은 앱이 시작해야 합니다. `dinput8.dll`은 **Play**를 누를 때 게임 폴더에 들어가고, Windows는 그것을 게임이 시작될 때만 읽습니다. 그 뒤에는 절대 읽지 않습니다. AMS2를 닫고 **Play**를 누르세요.
- **"백신도 다 꺼 놨는데 시간 초과가 났습니다"** - **AMS2 didn't start in time.** 은 모드의 파일 문제가 아닙니다. Steam이 2분 안에 게임을 띄우지 못했다는 뜻입니다. Steam이 바빴거나, 실행 선택창이 답을 기다리고 있었거나, 실행이 취소된 경우입니다. 앱을 열어 둔 채 **Play**를 다시 누르지 마세요. 게임이 마침내 응답하면 알아서 연결됩니다.
- **"Connecting…에서 계속 멈춰 있습니다"** - 거기 오래 머물지 않습니다. 몇 초 안에 **AMS2 has closed. Press Reconnect to launch it again.** 또는 **AMS2 is running but not linked to the app.** 중 하나로 바뀌고, 각각 위 표에 자기 줄이 있습니다. 정말로 거기 머물러 있다면 게임이 응답을 아예 안 하는 것이 아니라 느리게 하고 있는 것입니다. 특히 VR에서는 엔진의 응답이 15초쯤 더 걸릴 수 있습니다.
- **"게임을 두 개 띄웠는데 둘 다 연결되지 않았습니다"** - 연결을 쥘 수 있는 것은 한 번에 게임 하나뿐이고, 앱은 먼저 차지한 쪽과 대화합니다. 나머지는 연결이 전혀 없는 상태로 돌아갑니다. AMS2를 모두 닫고 **Play**를 한 번만 누르세요.
- **"Play를 눌러도 아무 일이 없고 버튼이 계속 흐립니다"** - 아직 **Play**라고 적혀 있다면 커리어가 선택되지 않은 것이고, 아래에 **Pick a career, or create one, to start**가 적혀 있습니다. **Launching AMS2…**인데 Steam이 열리지 않는다면 `dinput8.dll`을 넣지 못한 것입니다. 무언가가 격리했거나 AMS2가 닫히지 않은 경우입니다. 위 항목을 보세요.
- **"어제는 됐는데 오늘은 연결이 안 됩니다"** - 밤사이 AMS2가 업데이트되었다면 연결 대신 **AMS2 version not supported**가 뜹니다. **Check for a mod update**를 쓰세요.
- **"앱이 게임을 찾지 못합니다"** - 게임 폴더는 첫 실행 마법사의 **Finding Automobilista 2** → **Game installation**에서 한 번 정합니다. 탐색은 Steam 자체의 라이브러리 목록을 읽으므로 게임은 어느 드라이브에 있어도 되지만, Steam 자체가 원래 자리에 설치되어 있어야 합니다. 아니라면 **Not found**가 뜨고 **Choose folder…**로 폴더를 지정하게 됩니다.
- **"이걸 누구한테 보내야 합니다"** - **Settings** → **Support** → **View log**를 누르면 첨부할 파일 두 개가 든 폴더가 열립니다. 모든 실행 시도, 앱이 찾아냈거나 찾지 못한 모든 경로, 끊어진 연결이 전부 거기 기록됩니다.

## 함께 보기

- [설치](KO-Installing)
- [요구 사항과 호환성](KO-Requirements-And-Compatibility)
- [필수 AMS2 설정](KO-Required-AMS2-Settings)
- [VR로 플레이하기](KO-Playing-In-VR)
- [VR 문제 해결](KO-VR-Troubleshooting)
- [문제 해결](KO-Troubleshooting)
- [버그 신고하기](KO-Reporting-A-Bug)
- [용어집](KO-Glossary)

---

[English](Linking-With-AMS2) · [Español](ES-Linking-With-AMS2) · [Português](PT-Linking-With-AMS2) · [Italiano](IT-Linking-With-AMS2) · [Deutsch](DE-Linking-With-AMS2) · [Français](FR-Linking-With-AMS2) · [Русский](RU-Linking-With-AMS2) · **한국어**

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
