# 요구 사항과 호환성

Zero to Apex가 PC에서 필요로 하는 것, 어떤 버전의 Automobilista 2에서 검증되었는지, 그리고 모르는 환경을 만났을 때 어떻게 하는지를 다룹니다.

## 필요한 것

| | |
|---|---|
| Windows 10 또는 11, 64비트 | 앱은 Windows 프로그램입니다. Linux나 macOS용 빌드는 없습니다. |
| Steam으로 구매해 설치한 Automobilista 2 | **Play** 버튼이 Steam을 통해 게임을 시작하므로, Steam이 설치되어 있고 AMS2를 띄울 수 있어야 합니다. |
| 게임을 최소 한 번은 실행한 상태 | AMS2는 처음 실행될 때에야 사용자 폴더를 만들고, 앱은 거기서 화면 설정을 읽습니다. |
| Windows가 임시 파일에 쓰는 드라이브에 약 10GB의 여유 공간, 그리고 이후 남는 약 450MB | 첫 실행 때 여러분의 설치본에서 차량 사진과 서킷 지도를 만듭니다. 10GB는 임시로 쓰이며 단계가 끝나면 자동으로 회수됩니다. |
| 64비트 Windows용 .NET 런타임 | 이미지 단계에만 필요합니다. 없으면 다운로드 페이지를 안내하는 메시지가 뜨고, 단계를 건너뛰고 임시 이미지로 플레이할 수 있습니다. |

AMS2 안쪽 설정 두 가지도 맞아야 합니다. **Shared Memory**를 **Project CARS 2**로, 그리고 테두리 없는 창 모드입니다. [필수 AMS2 설정](KO-Required-AMS2-Settings)에서 둘 다 다루며, 창 모드 쪽은 첫 실행 마법사가 대신 확인해 줍니다.

모드가 하는 모든 일은 싱글플레이어입니다. 레이스를 게임 자체의 **Custom Race**에 써 넣고 결과를 읽어 올 뿐, 온라인 로비와는 아무 관계가 없습니다.

계정은 필요하지 않습니다. **Settings**(설정)의 **Connect Patreon**은 후원자 기능에만 쓰입니다. 모든 DLC가 필요하지도 않습니다. 보유하지 않은 콘텐츠를 쓰는 시리즈에는 **Requires DLC**가 뜨고 잠긴 채로 남으며, 커리어의 나머지는 그것 없이도 계속 굴러갑니다.

## 게임 찾기

첫 실행 마법사의 2단계 **Finding Automobilista 2**(게임 찾기)에는 줄이 둘 있습니다. **Game installation**(게임 설치 폴더)과 **Game user folder**(게임 사용자 폴더)입니다. 각 줄 끝에는 초록색 **Found**나 빨간색 **Not found**가 붙고, 옆에 **Choose folder…**가 있습니다. 둘 다 초록이 되기 전까지 **Continue**는 흐리게 남습니다.

자동 탐색이 아는 곳은 C: 드라이브의 표준 Steam 폴더 두 곳뿐입니다. *게임*이 어디에 있든 상관없습니다. 두 번째 디스크의 Steam 라이브러리도 정상적으로 찾아냅니다. 앱이 라이브러리 목록을 읽어 따라가기 때문입니다. 자동으로 찾지 못하는 것은 다른 곳으로 옮긴 Steam 클라이언트입니다. 그럴 때 **Game installation**이 **Not found**로 나오므로 그 폴더를 직접 지정하면 됩니다. 두 줄은 서로 독립적입니다. 사용자 폴더는 문서 폴더에서 찾으므로, 설치 폴더가 빨간데 사용자 폴더만 초록일 수도 있습니다.

자동 탐색에서 어느 줄이 **Not found**로 나오면 그 아래 문장이 무엇을 찾고 있었는지 알려 줍니다. 설치 폴더는 **Couldn't find AMS2AVX.exe there.**, 사용자 폴더는 **Couldn't find graphicsconfigdx11.xml there. Run the game once, then retry.** 입니다. 뒤쪽은 거의 언제나 게임을 설치만 하고 한 번도 켜지 않은 경우입니다. 그런 다음 직접 폴더를 골랐는데 그것이 잘못된 폴더라면, 줄에는 고른 경로가 표시되고 빨간색 그대로 남습니다.

## 화면

AMS2는 테두리 없는 창 모드로 돌아야 합니다. 마법사의 **Display requirement**(화면 모드 조건) 단계가 그 이유를 밝힙니다. **The app covers the game window in management mode, so AMS2 must run in borderless.** 앱이 설정을 읽어 **Borderless is enabled.** 또는 **AMS2 is not in borderless mode.** 중 하나를 보여 주고, 앞쪽을 읽기 전까지 **Continue**에는 불이 들어오지 않습니다.

**Fix it for me**를 누르면 대신 설정을 바꿔 주고, 원래 화면 설정 파일의 사본을 옆에 남겨 둡니다. 게임이 닫혀 있어야 합니다. AMS2가 열려 있으면 **Close AMS2 first so I can edit the display config.**가 뜨고 버튼은 비활성화됩니다. AMS2 안에서 직접 바꾸고 싶다면 게임에서 바꾼 뒤 **Re-check**를 누르세요.

트리플 모니터 환경이 여기서 걸리는 일이 많습니다. 그런 구성은 보통 전체 화면 모드로 두기 때문이고, 테두리 없는 창을 읽기 전까지 이 단계는 초록으로 바뀌지 않습니다.

해상도와 화면비는 그 외에는 자유롭습니다. 트리플 모니터, 울트라와이드, 특이한 화면비 모두 처리합니다. 모드가 레이스를 설정하려고 게임 메뉴를 훑을 때, 메뉴가 화면을 가득 채운다고 가정하는 대신 게임이 실제로 메뉴를 그리는 영역을 측정하기 때문입니다. 그래서 AMS2가 좌우에 검은 여백을 두고 메뉴를 가운데 그리는 넓은 데스크톱에서도 16:9 모니터 한 장과 똑같이 동작합니다.

앱 자체는 여러분의 모니터 중 하나에 뜨는 평범한 창입니다. 위치, 크기, 어느 모니터였는지, 최대화 상태였는지를 기억해 다음에 그 자리에 엽니다. 그 모니터가 더 이상 연결되어 있지 않으면 남아 있는 모니터에 엽니다. 관리 모드에서는 지금 있는 화면에서 전체 화면이 되고, 오른쪽 위의 ❐ 버튼으로 창 모드로 되돌립니다. 그 선택은 유지됩니다. 앱은 마지막에 고른 쪽으로 돌아옵니다.

## 어떤 AMS2 버전이 되는가

모드의 각 릴리스는 게임의 특정 빌드에서 검증되며, 현재는 1.6.9.9와 1.6.9.91입니다. 기준이 되는 목록은 다른 어디에 적힌 것이 아니라 앱에 찍힌 목록입니다.

목록에 없는 빌드에서 **Play**를 누르면, 앱은 아무것도 시작하지 않고 멈춘 뒤 호박색 패널 **AMS2 version not supported**를 띄웁니다. 게임에서 읽은 버전과 이 빌드가 지원하는 버전을 함께 알려 줍니다. 빠져나갈 길은 둘입니다. **Check for a mod update**는 더 새로운 Zero to Apex를 찾고, 있으면 **Install now**로 바뀝니다. **Continue anyway (at your own risk)**는 그대로 진행하며, 패널이 무엇을 감수하는 것인지 밝힙니다. 검증되지 않은 빌드에서 돌리면 게임이 튕길 수 있습니다.

버전을 아예 읽지 못하는 경우에는 막지 않고 게임이 정상적으로 실행됩니다.

조용한 두 번째 경우도 있습니다. 게임이 시작되고 연결까지 되었지만 모드가 그 빌드에 붙지 못하는 경우입니다. 그러면 **Hub**(요약 화면)에 호박색으로 **Safe mode: this AMS2 build is not supported; game actions are disabled.**가 뜹니다. 커리어를 둘러볼 수는 있지만, 모드가 따라잡기 전까지 게임과 관련된 것은 아무것도 동작하지 않습니다.

## 그래픽 드라이버와 오버레이

다른 프로그램이 AMS2와 화면 사이에 자기 레이어를 끼워 넣으면, 모드의 게임 내 패널이 그릴 자리를 잃을 수 있습니다. 레이스는 제대로 설정되는데 게임에서는 아무 일도 일어나지 않는 것처럼 보입니다.

모드는 게임이 시작될 때 그런 감싸기를 감지해, 원인이 된 프로그램 이름을 지원 로그에 적습니다. NVIDIA Smooth Motion을 인식했을 때는 해결책까지 함께 적습니다. NVIDIA App > Graphics > Automobilista 2 > Smooth Motion을 끄고 게임을 다시 시작하라는 내용입니다. 그 외의 경우에는 캡처·오버레이 도구를 닫거나 AMS2에 대한 DirectX 후킹을 끄고 게임을 다시 시작하라고 안내합니다. 로그는 **Settings**, **Support**, **View log**에서 읽습니다.

## 메모리

**Race**를 눌렀을 때 한참 멈춰 버리고, 그동안 게임의 메모리 사용량만 올라가는 PC가 있습니다. 그에 대한 스위치는 **Play** 화면 왼쪽 아래에 있습니다. **Low RAM (experimental)** 입니다. 툴팁이 무엇을 맞바꾸는지 알려 줍니다. 레이스가 로딩되는 동안 모드가 하는 무거운 전체 메모리 탐색을 생략합니다. 다음번에 게임을 띄울 때부터 적용됩니다.

## 다른 모드와 함께 쓰기

게임 안으로 들어가기 위해 모드는 실행 전에 `dinput8.dll`이라는 파일을 AMS2 폴더에 넣고, 게임은 시작할 때 그것을 읽어 들입니다. 알아 둘 만한 결과가 셋 있습니다.

이 파일은 앱을 닫을 때 제거됩니다. AMS2가 아직 열려 있다면 앱은 게임이 닫히기를 잠시 기다립니다. Windows는 게임이 읽어 들인 파일을 지우지 못하기 때문입니다. 그때 지우지 못했다면 다음번 앱 시작 때 정리됩니다. 그래서 Zero to Apex를 닫은 채 Steam에서 바로 실행한 AMS2는 순정 게임 그대로입니다.

다른 모드가 넣어 둔 같은 이름의 파일이 이미 있었다면, 옆으로 치워 둘 뿐 덮어쓰지 않으며, 우리 파일이 제거될 때 되돌려 놓습니다. 다만 우리 파일이 자리를 잡고 있는 동안에는 그 모드가 로드되지 않습니다. 다른 방식으로 게임에 붙는 것들은 영향을 받지 않고, 휠과 페달 입력은 손대지 않은 채 그대로 통과합니다.

Windows는 그 파일을 게임이 시작될 때만 읽습니다. 그래서 AMS2를 직접 켠 다음 앱을 열면 **AMS2 is running but not linked to the app.**이 뜨고 주 버튼이 **Restart AMS2**로 바뀝니다. 그것을 눌러도 아직 아무것도 닫히지 않습니다. 먼저 스스로를 설명합니다. **AMS2 is already open. Windows only reads the overlay file when the game starts, so it has to be restarted. Any race in progress will be lost.** 그리고 **Yes, close and restart**를 한 번 더 누를 때까지 기다립니다.

설치본의 나머지는 건드리지 않습니다. 모드는 자체 AI 그리드를 게임의 AI 드라이버 폴더에 써 넣고, 원래 있던 파일은 백업합니다. **Restore originals**가 그것을 되돌려 놓고 모드가 쓴 것을 지웁니다. 버튼은 **Play** 화면 왼쪽 아래, 버전 번호 옆에 있고 두 번 눌러야 합니다. 두 번째에는 **Confirm restore**라고 적혀 있습니다. 게임이 닫혀 있을 때만 동작하며, 아니면 **Close Automobilista 2 first — its files are in use while the game runs.**가 뜹니다. 다음에 **Play**를 누르면 모드는 그리드를 다시 써 넣습니다.

선택 사항인 실제 리버리는 게임의 `Overrides` 폴더에 설치됩니다. 수동으로 스킨을 설치할 때와 같은 자리입니다.

## 백신

보안 프로그램이 위의 파일이나 앱 자체에 관심을 보이는 일이 있습니다. 격리되면 **Play**가 실패하면서 **AMS2 bridge could not start** 패널과 무엇이 없는지 알려 주는 줄, 그리고 세 단계 안내가 뜹니다. Windows 보안의 보호 기록에서 격리된 Zero to Apex 항목을 확인할 것, 공식 릴리스에서만 다시 설치하고 공개된 SHA-256을 대조할 것, 그리고 차단된 것이라면 해당 파일을 보안 업체에 오탐으로 제출할 것입니다. 이미지 생성 단계도 같은 식으로 막힐 수 있고, 그때는 이렇게 말합니다. **The extraction tool that ships with the app (PCarsTools.exe) is damaged, so it cannot start.**

## Linux, Proton, Steam Deck

지원하지 않습니다. 공개된 것은 Windows 설치 프로그램뿐이고, 테스트된 환경은 64비트 Windows 10 또는 11뿐입니다. Steam Deck도 같은 Linux 스택 위에서 돌아가므로 답은 같습니다.

Proton이 Windows 프로그램을 실행하다 보니 이 질문은 계속 돌아옵니다. 문제는 Zero to Apex가 게임 옆에서 그냥 돌아가는 프로그램이 아니라는 점입니다. Steam 라이브러리를 읽고, 게임 폴더에 파일을 넣고, Steam을 통해 게임을 띄우고, 실행 중인 게임에 붙고, 그동안 내내 게임의 사용자 폴더를 읽고 씁니다. 이 하나하나가 앱과 게임 사이의 경계를 넘나드는 일인데, 호환 계층 안에서 둘은 누군가 일부러 같은 공간을 쓰게 만들지 않는 한 서로 다른 세계입니다. 앱에는 그런 준비가 전혀 없고, 그 환경에서 검증된 부분도 전혀 없습니다. 일부를 돌리는 데 성공하더라도, 나머지가 안 되는 부분은 도와드릴 수 없습니다.

## VR

VR은 지원하며 별도 페이지가 있습니다. 요약하면, **Play** 화면의 한 줄에서 **Flat**과 **VR**을 전환하고, **VR**에서는 런타임을 **SteamVR**, **Oculus VR**, 또는 Steam 자체 실행 선택창이 필요한 경우를 위한 **Choose in Steam** 중에서 고릅니다. 헤드셋 안의 떠 있는 패널은 SteamVR과 Oculus에서 동작합니다. OpenComposite가 활성 런타임이면 그 패널은 뜨지 않습니다. 게임은 여전히 VR로 돌아가고, 앱은 모니터에 남으며, 그 이유가 지원 로그에 기록됩니다.

## 뭔가 이상해 보인다면

- **"Not found라는데 게임은 분명히 D: 드라이브에 있습니다"** - 드라이브는 문제가 아닙니다. 앱은 어떤 Steam 라이브러리든 찾아냅니다. 표준 위치에서만 찾는 것은 Steam 클라이언트 자체입니다. **Game installation** 줄의 **Choose folder…**로 AMS2AVX.exe가 든 폴더를 지정하세요.
- **"Continue가 흐려서 마법사를 넘어갈 수 없습니다"** - 탐색 단계의 두 줄 중 하나가 초록이 아니거나, 화면 단계가 아직 테두리 없는 창을 읽지 못한 것입니다. 두 관문 모두 지금 보고 있는 단계 안에 있습니다.
- **"모니터 세 장에서는 시작되지 않습니다"** - 트리플 모니터는 지원합니다. **Display requirement** 단계부터 확인하세요. 그런 구성은 보통 전체 화면으로 두기 때문에, **Borderless is enabled.**를 읽기 전까지 마법사는 넘어가지 않습니다. 그다음에는 앱 창이 지금 보고 있지 않은 모니터에 열렸는지 확인하세요. 앱은 마지막으로 두었던 자리에 다시 엽니다.
- **"AMS2 didn't start in time."** - 앱은 게임이 나타나기를 2분 동안 기다립니다. Steam 자체 업데이트, 셰이더 재빌드, 느린 디스크가 그 시간을 넘길 수 있습니다. 게임이 뜨면 **Play**를 다시 누르세요.
- **"호박색 패널이 내 AMS2 버전은 지원되지 않는다고 합니다"** - 게임이 모드보다 먼저 패치된 것입니다. **Check for a mod update**를 먼저 쓰세요. 튕길 위험을 감수하겠다면 **Continue anyway (at your own risk)**가 있습니다.
- **"Hub에 Safe mode라고 뜨고 게임 관련 기능이 하나도 안 됩니다"** - 연결은 되었지만 모드가 그 AMS2 빌드에 붙지 못하는 상태입니다. 원인도 해법도 같습니다. 모드를 업데이트하세요.
- **"생성이 실패하면서 .NET 얘기를 합니다"** - 게임 파일을 읽는 도구에 64비트 .NET 런타임이 필요합니다. 설치하고 **Retry**를 누르거나, **Continue**를 눌러 넘어간 뒤 나중에 **Settings**에서 이미지를 만드세요.
- **"Not enough temporary disk space (~10 GB needed during generation)."** - 필요한 공간은 Windows가 임시 파일을 두는 드라이브, 보통은 Windows가 설치된 드라이브에 있어야 합니다. 게임이 들어 있는 드라이브가 아닙니다.
- **"AMS2는 돌아가는데 게임 안에서 모드 화면이 전혀 안 보입니다"** - 무언가가 렌더러를 감싸고 있을 가능성이 큽니다. 먼저 지원 로그를 읽으세요. 프로그램 이름이 적혀 있습니다. NVIDIA Smooth Motion과 Automobilista 2에 걸린 NVIDIA App 재정의가 흔한 원인이고, 캡처·오버레이 도구가 그다음입니다. 원인을 끄고 게임을 다시 시작하세요.
- **"Steam에서 AMS2를 켰더니 앱이 연결되지 않습니다"** - 게임은 모드의 파일을 시작할 때만 읽으므로 다시 시작해야 합니다. 버튼이 바로 그것을 해 줍니다.

## 함께 보기

- [설치](KO-Installing)
- [AMS2와 연결하기](KO-Linking-With-AMS2)
- [필수 AMS2 설정](KO-Required-AMS2-Settings)
- [업데이트와 제거](KO-Updating-And-Uninstalling)
- [VR로 플레이하기](KO-Playing-In-VR)
- [DLC와 없는 콘텐츠](KO-DLC-And-Missing-Content)
- [세이브가 저장되는 곳](KO-Where-Your-Save-Lives)
- [버전과 업데이트](KO-Versions-And-Updates)
- [문제 해결](KO-Troubleshooting)
- [알려진 한계](KO-Known-Limitations)

---

[English](Requirements-And-Compatibility) · [Español](ES-Requirements-And-Compatibility) · [Português](PT-Requirements-And-Compatibility) · [Italiano](IT-Requirements-And-Compatibility) · [Deutsch](DE-Requirements-And-Compatibility) · [Français](FR-Requirements-And-Compatibility) · [Русский](RU-Requirements-And-Compatibility) · **한국어**

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
