# 업데이트와 제거

앱이 스스로 업데이트하는 방식, Automobilista 2 폴더에 무엇을 써 넣는지, 그리고 그 모든 파일을 어떻게 되돌리는지를 다룹니다.

## 앱 업데이트

앱은 열릴 때마다 새 버전을 확인합니다. 있으면 **Update available**이라는 제목의 패널이 뜨고, 버전 번호와 **What's new** 목록, 버튼 두 개가 함께 나옵니다.

**What's new**는 변경 사항마다 헤드라인 한 줄이고, 옆에 변경 개수가 붙습니다. **Show the detail**을 누르면 각 헤드라인 아래 설명이 펼쳐지고, **Headlines only**로 다시 접습니다. 릴리스 노트가 그런 형식으로 작성되지 않았다면 그 블록은 아예 그려지지 않고, 패널의 나머지는 평소처럼 동작합니다.

**Later**는 다음번에 앱을 열 때까지 패널을 치워 둡니다. 이미 시작한 레이스 위로는 절대 뜨지 않습니다.

직접 찾아볼 수도 있습니다. **Settings**(설정) → **Updates**에는 **Current version**과 **Check for updates** 버튼이 있고, **You are up to date**나 사용 가능한 버전으로 답한 뒤 같은 **What's new** 블록과 **Install now** 버튼을 보여 줍니다. **Play** 버튼이 있는 화면은 왼쪽 아래 구석에 설치된 버전을 찍고, 그 옆에 같은 상태 줄을 붙입니다.

**Install now**를 누르면 릴리스를 내려받으며 **Downloading…**과 진행률을 보여 준 뒤 **Restarting to apply the update…**라고 말하고 앱을 다시 시작합니다. 실패하면 **Update error**와 함께 이유가 뜨고 아무것도 설치되지 않습니다. 그러면 시작 패널에는 **Later**만 남고, **Settings** → **Updates**의 버튼은 **Check for updates**로 돌아가므로 거기서 다시 시도하면 됩니다. 앱은 공식 릴리스에서만 업데이트를 받으며, 그 항목 아래 줄이 바로 그 이야기입니다.

업데이트를 설치하기 전에 Automobilista 2를 닫으세요. 업데이트는 게임을 대신 닫아 주지 않고 AI 파일도 건드리지 않지만, 마무리를 위해 앱이 다시 시작되며 이미 실행 중인 게임은 시작할 때의 빌드를 그대로 유지합니다. 이미 열려 있는 게임에 붙으려 하면 앱이 스스로 이렇게 말합니다. *Windows only reads the overlay file when the game starts, so it has to be restarted.*

## 업데이트가 커리어에 미치는 영향

없습니다. 커리어, 프로필, 설정, 로그는 `%LOCALAPPDATA%\ZeroToApex`에 있고 어떤 업데이트도 그 폴더를 건드리지 않습니다. 예전 빌드에서 쓴 세이브는 업데이트 후에도 카테고리별 난이도, 날씨 모드, 옐로 플래그 설정, 텔레메트리 선택, 계약을 그대로 유지한 채 열립니다. 커리어가 예전 폴더 이름을 쓰던 빌드에서 왔더라도 앱은 여전히 찾아냅니다. 세이브 폴더 밖에 흩어져 있던 커리어는 다음 시작 때 시즌과 챔피언십 순위까지 포함해 폴더 안으로 정리되고, 이미 있는 더 새로운 커리어를 덮어쓰는 일은 없습니다.

업데이트가 바꾸는 것은 모드 자체의 데이터입니다. 캘린더, 시리즈, 추천 리버리 목록이죠. 앱은 시작할 때마다 그 데이터를 확인하고 달라졌으면 새 버전을 복사해 넣습니다. 그래서 설치 후 첫 시작 때 반영되는데, 그 첫 시작이 바로 업데이트 프로그램이 대신 해 주는 재시작입니다.

## Automobilista 2 업데이트 뒤에

게임 자체가 업데이트되면 해 둘 만한 일이 둘 있습니다.

새 차와 새 트랙에는 사진이 필요합니다. **Settings** → **Game assets** → **Regenerate**이고, 무엇을 할지 스스로 알려 줍니다. *Regenerate after an AMS2 update to pick up new cars and tracks. Existing images are kept; only missing ones are created.*

모드가 게임을 아직 따라잡지 못했다면 **AMS2 version not supported** 화면이 뜹니다. 지금 가진 버전과 이 빌드가 지원하는 버전을 알려 주고 **Check for a mod update**와 **Continue anyway (at your own risk)**를 제시합니다. 두 번째보다 첫 번째를 먼저 쓰세요.

## 모드가 게임 폴더에 써 넣는 것

세 가지이고, 되돌리는 방법도 각각 다릅니다.

| 무엇 | 어디에 | 누가 되돌리나 |
|---|---|---|
| 여러분이 달리는 클래스의 AI 그리드 | `UserData\CustomAIDrivers` | **Restore originals**와 제거 프로그램 |
| 게임이 모드를 읽어 들이는 파일 `dinput8.dll` | 게임 실행 파일 옆 | 앱을 닫을 때 앱이, 그리고 제거 프로그램 |
| **Skins**(스킨) 탭에서 설치한 리버리 팩 | `Vehicles\Textures\CustomLiveries\Overrides` | 아무도 |

그리드를 쓰기 전에 모드는 해당 클래스의 여러분 파일을 옆으로 치워 보관합니다. 덮어쓴 적이 없는 파일은 모드가 손댈 것이 아니므로 그대로 둡니다.

`dinput8.dll`은 Alt+F4를 포함해 앱을 닫을 때 제거되고, 앱이 정상 종료되지 않고 죽었다면 다음 시작 때 정리됩니다. Windows는 게임이 열어 둔 파일을 지우지 못하므로, Automobilista 2가 아직 실행 중이면 앱은 게임이 종료되기를 기다렸다가 제거합니다. 게임이 그 대기보다 오래 남아 있으면 다음번 앱 시작 때 처리합니다. 원래 여러분의 `dinput8.dll`이 있었다면 같은 이름 뒤에 `.ztobak`을 붙여 옆으로 치워 두었다가, 모드의 사본이 사라질 때 되돌려 놓습니다.

## 원래 AI 파일 되찾기

버튼은 **Play**가 있는 화면 왼쪽 아래 구석, 버전과 같은 줄에 있습니다. **Restore originals**입니다. **Confirm restore**와 **Cancel**로 바뀌어 두 번 클릭을 요구하는데, 파일을 덮어쓰기 때문입니다. 버튼에 커서를 올리면 규칙 전체가 나옵니다. *The career mod writes its own AI grids to UserData\CustomAIDrivers, backing up any file you already had. This restores your originals and removes the mod's files. Close AMS2 first; the mod will rewrite its grids next time you play.*

Automobilista 2는 닫혀 있어야 합니다. 게임이 실행 중이면 **Close Automobilista 2 first — its files are in use while the game runs.**가 뜨고 아무것도 건드리지 않습니다. 게임이 실행 중인지 판단할 수 없을 때도 같은 식으로 거부하면서 마주친 오류를 대신 보여 줍니다. 닫힌 상태에서만 동작합니다. 앱이 게임을 띄우는 중이거나 아직 연결 중일 때도 버튼은 흐려지므로, 그 화면이 안정될 때까지 기다리세요.

성공하면 **Done — {n} of your files restored, {n} mod files removed.**라고 답합니다. 서로 다른 두 개의 수치입니다. 복원은 여러분의 파일을 되돌려 놓은 것이고, 제거는 여러분 파일이 원래 없던 클래스에서 모드의 그리드를 지운 것입니다. 첫 번째 숫자가 예상보다 작다면 그것이 설계입니다. 가져간 것만 돌려줍니다.

복원은 다음 실행까지만 유지됩니다. **Play**를 누르면 게임이 시작되기 전에 모드가 그리드를 다시 써 넣으므로, 이름 있는 라이벌들이 돌아오고 여러분의 파일은 다시 옆으로 치워집니다. 그 폴더를 영영 건드리지 않게 하려면 제거하거나, 앱에서 게임을 띄우지 않으면 됩니다.

직접 확인하고 싶다면 백업은 같은 폴더 안, 가져간 파일 바로 옆에 있습니다. 여러분의 원본은 제 이름을 그대로 지킨 채 뒤에 `.careerbak`만 붙습니다. 그 폴더에서 그 단어로 검색하면 모드가 옆으로 치워 둔 파일이 전부 나옵니다. 손으로 하나를 되돌리는 일은 게임을 닫고, 모드가 쓴 파일을 지우고, 뒤에 붙은 부분을 떼어 내는 것이 전부입니다. 버튼은 그것을 전부에 대해 한 번에 해 줍니다.

이 버튼은 그 폴더 하나만 건드립니다. `dinput8.dll`은 여기 포함되지 않고, 앱을 닫을 때 사라집니다.

두 수치 모두 로그에 남으므로 **Settings** → **Support** → **View log**에서 실제로 실행되었는지 나중에 확인할 수 있습니다.

**No configuration found — complete the first-run wizard first.** 이 메시지는 앱이 Automobilista 2가 어디 설치되어 있는지 모른다는 뜻입니다. 설정이 없을 때 앱이 띄우는 시작 마법사를 끝내고 다시 시도하세요.

## 제거

**Zero to Apex**는 다른 프로그램과 똑같이 Windows에서 제거합니다.

확인 페이지에 자체 체크박스가 하나 있습니다. **Delete the application data**이고, 기본은 해제 상태입니다.

- 해제해 두면 `%LOCALAPPDATA%\ZeroToApex`가 커리어, 프로필, 설정, 로그와 함께 그대로 남습니다. 나중에 다시 설치하면 곧바로 이어서 쓸 수 있습니다.
- 체크하면 그 폴더가 커리어까지 포함해 삭제됩니다. 앱은 어디에도 사본을 남기지 않습니다. 조금이라도 망설여진다면 먼저 폴더를 다른 곳에 복사해 두세요.

그다음 게임 폴더를 정리하는데, 그 과정을 말로 알려 줍니다.

1. Automobilista 2가 열려 있으면 *Automobilista 2 is running and must be closed to restore your AI files and remove dinput8.dll from the game folder. Anything you have on track will be lost. Click OK to close it, or Cancel to stop the uninstall.* Cancel을 누르면 아무것도 바뀌지 않은 채 제거가 중단됩니다.
2. 닫는 데 실패하면 *Could not confirm Automobilista 2 was closed. If it is still running, the next step may offer a retry.*
3. 버튼이 하는 것과 똑같이 AI 파일을 복원하고, 게임 폴더에서 `dinput8.dll`을 빼냅니다.
4. 그 파일이 아직 잠겨 있으면 *dinput8.dll may still be in use, or the restore step failed to run. Close Automobilista 2 and retry, or cancel and remove it by hand later.* 게임이 정말로 사라진 뒤에 다시 시도하세요.
5. 그 밖에 문제가 있었다면 *Cleanup finished with warnings (code N). If Automobilista 2 misbehaves, check for a leftover dinput8.dll in the game folder.* 제거 자체는 끝까지 진행됩니다. 그 숫자는 버그 신고에 적어 둘 만합니다.

데이터 삭제는 그 정리가 끝난 뒤 마지막에 이루어집니다. 앞의 두 확인창 중 어느 쪽에서든 취소하면 제거는 거기서 멈추고, 아무것도 바뀌지 않으며 커리어도 그대로입니다. 파일 잠김 확인창에서 취소하면 반대로 제거가 끝까지 진행됩니다. 그 파일은 나중에 손으로 지울 수 있도록 게임 폴더에 남고, **Delete the application data**를 체크해 두었다면 데이터는 그대로 삭제됩니다.

## 제거해도 남는 것

리버리입니다. **Skins** 탭은 팩을 Automobilista 2 자체에 설치합니다. `Vehicles\Textures\CustomLiveries\Overrides` 아래에 차 하나당 폴더 하나씩이고, 이것은 모드 콘텐츠가 아니라 게임 콘텐츠입니다. 게임은 이 모드가 설치되어 있든 아니든 그 리버리를 읽고, 다른 데서 받은 팩도 같은 자리에 들어가며, 폴더를 비우면 남의 작업물까지 함께 지워집니다. 그래서 제거 프로그램은 그 폴더를 아예 열지 않습니다. 리버리를 없애려면 게임을 닫고 원하지 않는 차 폴더를 지운 뒤 AMS2를 다시 시작하세요.

화면 설정도 남습니다. 시작 마법사의 **Fix it for me**로 게임을 테두리 없는 창으로 바꿨다면 그 수정은 게임 자체의 화면 설정에 들어갔고, 제거해도 되돌아가지 않습니다. 수정 전 파일의 사본이 바로 옆에 있습니다. 원하는 창 모드는 게임의 영상 설정에서 지정하세요.

그리고 여러분 자신의 AI 파일이 남는데, 그것이 복원 단계의 목적입니다. 제거가 끝나면 그 폴더에는 여러분이 넣어 둔 것만 남습니다.

## 처음부터 다시 시작하기

다른 방법을 다 써 봐도 사라지지 않는 문제라면, 모드를 첫날 상태로 되돌리는 것이 답일 때가 있습니다. 순서가 중요하고, 그 안에 함정이 하나 있습니다.

1. **커리어부터 밖으로 복사하세요.** 커리어가 들어 있는 폴더는 `%LOCALAPPDATA%\ZeroToApex\saves\profiles`입니다. 다른 곳에 복사해 두세요. 바탕화면이면 충분합니다. 이 아래 단계들은 지우기 전에 묻지 않습니다.
2. **Windows에서 제거하세요.** 폴더를 지우는 방식이 아닙니다. 여러분 자신의 AI 파일을 되돌리고 게임 폴더에서 `dinput8.dll`을 빼내는 것은 제거 프로그램이고, 손으로 지우면 그 둘 다 건너뛰게 됩니다. 뜨는 확인창에는 답을 하세요. 위의 제거 항목에서 하나씩 짚어 두었습니다.
3. **그다음 남은 폴더 두 개를 지웁니다.** 여기가 함정입니다. 같은 자리에 폴더가 둘 있고, 이름은 띄어쓰기만 다릅니다.

   | 폴더 | 무엇이 들어 있나 |
   |---|---|
   | `%LOCALAPPDATA%\Zero to Apex` | 설치 프로그램이 넣어 둔 애플리케이션 자체 |
   | `%LOCALAPPDATA%\ZeroToApex` | 여러분의 커리어, 설정, 로그, 내려받은 데이터 |

   이름이 바뀌기 전부터 남아 있던 폴더가 눈에 띄면 그것도 지우세요. `%LOCALAPPDATA%\AMS2Career`입니다. 커리어는 거기서 자동으로 옮겨졌으므로 지금은 필요한 것이 하나도 들어 있지 않습니다.
4. **다시 설치하세요.** 그리고 처음 설치할 때처럼 시작 마법사에 게임 위치를 알려 주세요.
5. **커리어를 되돌려 놓으세요.** 마법사의 **Import existing save**(기존 세이브 가져오기)를 쓰거나, 1단계에서 복사해 둔 폴더를 원래 자리에 다시 넣으면 됩니다.

깨끗하게 다시 설치해도 건드리지 않는 것이 둘 있습니다. 어느 쪽도 모드의 것이 아니기 때문입니다. Automobilista 2에 설치한 리버리, 그리고 마법사에 맡겨 바꿨다면 테두리 없는 창 설정입니다. 둘 다 위의 제거해도 남는 것에서 다루었습니다.

## 뭔가 이상해 보인다면

- **"제거했는데 모드의 스킨이 게임에 그대로 있습니다"** - 그것은 모드 파일이 아니라 여러분이 Automobilista 2에 설치한 리버리이고, 제거 프로그램은 게임의 리버리 폴더를 일부러 건드리지 않습니다. 게임을 닫고 `Vehicles\Textures\CustomLiveries\Overrides` 아래에서 원하지 않는 차 폴더를 지우세요.
- **"Restore originals가 AMS2를 닫으라는데 게임은 닫혀 있습니다"** - 뒤에 남은 프로세스도 실행 중으로 칩니다. 작업 관리자에서 AMS2AVX.exe를 찾아 정리한 뒤 다시 시도하세요. 그 문장이 아니라 낯선 오류가 떴다면 확인 과정 자체가 실패한 것이고, 그때는 아무것도 건드리지 않습니다. 의도된 동작입니다.
- **"파일을 복원했는데 모드의 드라이버가 그리드에 다시 나왔습니다"** - **Play**는 실행할 때마다 그리드를 다시 씁니다. 복원은 그때까지만 유지됩니다.
- **"복원된 파일 수가 폴더에 있는 파일 수보다 적습니다"** - 옆으로 치워 두었던 파일만 되돌려 놓습니다. 나머지는 애초에 덮어쓴 적이 없습니다.
- **"제거했는데도 게임이 모드가 있는 것처럼 동작합니다"** - 게임 폴더에 `dinput8.dll`이 남은 것이고, 정리 경고가 가리키는 것이 정확히 그 상황입니다. 게임을 닫고 지우세요. 원래 여러분의 파일이 있었다면 그 옆에 `.ztobak`이 붙은 사본이 있으니, 그 부분을 떼어 내면 원래대로 돌아갑니다.
- **"업데이트했는데 캘린더나 시리즈가 여전히 예전 것처럼 보입니다"** - 새 데이터는 업데이트 뒤 첫 앱 시작 때 반영됩니다. 앱을 완전히 닫았다 다시 열고, 그다음 AMS2를 재시작해 그리드를 다시 읽게 하세요.
- **"업데이트 패널이 계속 다시 나옵니다"** - **Later**는 그 세션 동안만 숨깁니다. 영구적이지 않습니다.
- **"Delete the application data를 체크했는데 커리어를 되찾고 싶습니다"** - 사본을 남긴 곳은 없습니다. 예전에 받아 둔 `career.sav`가 있다면 시작 마법사의 **Import existing save**로 가져올 수 있습니다.

## 함께 보기

- [설치](KO-Installing)
- [세이브가 저장되는 곳](KO-Where-Your-Save-Lives)
- [요구 사항과 호환성](KO-Requirements-And-Compatibility)
- [리버리와 스킨 팩](KO-Skins-And-Liveries)
- [라이벌과 그리드](KO-Rivals-And-Grids)
- [버전과 업데이트](KO-Versions-And-Updates)
- [문제 해결](KO-Troubleshooting)

---

[English](Updating-And-Uninstalling) · [Español](ES-Updating-And-Uninstalling) · [Português](PT-Updating-And-Uninstalling) · [Italiano](IT-Updating-And-Uninstalling) · [Deutsch](DE-Updating-And-Uninstalling) · [Français](FR-Updating-And-Uninstalling) · [Русский](RU-Updating-And-Uninstalling) · **한국어**

_Zero to Apex 0.6.5 - page reviewed 2026-09-02._
_Automatic adaptation of the English original. Corrections welcome on Discord._

_This wiki is regenerated from the app itself; edits made here are overwritten._
