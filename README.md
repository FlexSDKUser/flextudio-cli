# Flextudio-CLI

Claude Code에서 플렉스튜디오를 사용할 수 있게 해 주는 명령줄 도구입니다.

만들고 싶은 화면을 요청하면 Claude Code가 브라우저 창에서 스튜디오, 콘솔, 디버거를 조작해 시나리오를 만들고, 수정하고, 점검한 뒤 앱에 반영합니다. 모든 작업은 그 창에서 직접 지켜볼 수 있습니다. 로그인과 라이브 반영 확인은 개발자가 직접 합니다.

**[사용 가이드](https://docs.flextudio.com/flextudio/cli/getting-started)** · [설치하기](https://docs.flextudio.com/flextudio/cli/getting-started/install) · [요청 예시와 전체 명령](https://docs.flextudio.com/flextudio/cli/appendix/command) · [오류 해결 방법](https://docs.flextudio.com/flextudio/cli/appendix/troubleshooting) · [릴리스](https://github.com/FlexSDKUser/flextudio-cli/releases)

이 저장소에는 설치 파일과 안내만 있습니다. 화면을 보며 따라 하려면 사용 가이드를 참고하세요.

## 할 수 있는 일

| 작업 | 이렇게 요청합니다 | 가이드 |
|---|---|---|
| 화면 만들기 | 발주 목록 화면을 만들어줘. 행을 누르면 상세 팝업이 열리게 하고, 데이터는 예시로 넣어줘 | [화면 생성](https://docs.flextudio.com/flextudio/cli/feature/screen) |
| 디자인 맞추기 | 이 `DESIGN.md` 기준으로 이 시나리오 전체 디자인을 맞춰줘 | [공통 디자인 구성](https://docs.flextudio.com/flextudio/cli/feature/design) |
| 데이터 연결 | 이 SP 연동 규격서대로 조회 버튼에 서비스를 연결해줘 | [K-System](https://docs.flextudio.com/flextudio/cli/advanced/k-system) · [외부 API · FlexSQL](https://docs.flextudio.com/flextudio/cli/advanced/api) |
| 공통 함수와 스타일 | 금액 형식 함수를 공통 JS로 올려서 이 앱 화면들이 같이 사용하게 해줘 | [공통 함수와 웹 호스팅](https://docs.flextudio.com/flextudio/cli/feature/hosting) |
| 수정과 디버깅 | 저장 버튼을 눌러도 반응이 없어. 원인 찾아서 고쳐줘 | [수정 및 디버깅](https://docs.flextudio.com/flextudio/cli/feature/fix) |
| QA | 이 시나리오 QA 진행해줘 | [QA](https://docs.flextudio.com/flextudio/cli/feature/health-check) |
| 앱 반영 | 저장하고 shop 앱에 반영해줘. 반영한 뒤 앱의 탭과 메뉴 화면을 모두 열어서 확인해줘 | [배포 및 앱 반영](https://docs.flextudio.com/flextudio/cli/feature/deploy) |
| 문서 만들기 | 이 시나리오 화면설계서를 만들어줘 | [요청 예시와 전체 명령](https://docs.flextudio.com/flextudio/cli/appendix/command) |

## 필요한 것

- **PC**: Windows 10 이상, macOS, Linux. 처음 설치할 때 약 50MB를 내려받습니다.
- **플렉스튜디오 계정**과 작업할 워크스페이스 권한
- **[Claude Code](https://code.claude.com/docs/en/setup)** (Claude 구독). Windows에서는 Git for Windows도 함께 설치합니다.
- **브라우저**: Chrome, Edge, Whale, Brave, Vivaldi, Chromium 중 하나. PC의 기본 브라우저로 열고, 기본이 Safari나 Firefox면 설치된 Chrome 등을 대신 엽니다.
- **Python 3.10 이상 또는 uv**: 둘 다 없으면 설치 스크립트가 uv를 프로그램 폴더 안에 내려받습니다.

Node는 따로 설치하지 않아도 됩니다.

## 설치

작업할 폴더에서 아래 한 줄을 실행합니다. 실행한 폴더가 작업 폴더가 됩니다.

Windows (PowerShell):

```powershell
iex ([Text.Encoding]::UTF8.GetString((iwr -useb https://github.com/FlexSDKUser/flextudio-cli/releases/latest/download/install.ps1).RawContentStream.ToArray()))
```

macOS · Linux:

```bash
curl -fsSL https://github.com/FlexSDKUser/flextudio-cli/releases/latest/download/install.sh | bash
```

터미널을 새로 열어 `flextudio-cli --version`을 실행했을 때 버전이 나오면 설치가 끝난 것입니다. macOS에서는 설치가 끝날 때 `flextudio-cli 알림`을 허용할지 한 번 묻습니다.

> [!WARNING]
> **작업 폴더는 이렇게 고릅니다.**
> - OneDrive, iCloud Drive, Google Drive, Dropbox처럼 동기화되는 폴더는 쓰지 않습니다. 로그인 정보가 클라우드로 올라가고 파일이 잠겨 손상됩니다. 설치 스크립트가 알아채면 멈추지만 모두 알아채지는 못합니다. 바탕 화면과 문서 폴더도 동기화되는 PC가 많습니다.
> - 홈 폴더 자체에서 실행하지 않습니다. 프로그램만 설치되고 작업 폴더는 만들어지지 않습니다.
> - Windows에서는 짧은 경로를 권장합니다.

<details>
<summary><b>설치 옵션</b> — PATH · 알림 끄기, 다시 설치, 버전 고정</summary>

<br>

Windows는 설치 한 줄보다 먼저 환경 변수를 넣습니다. PATH와 알림 선택은 다음 업데이트에도 그대로 적용됩니다.

| 하고 싶은 일 | macOS · Linux | Windows |
|---|---|---|
| PATH에 넣지 않기 | `… \| bash -s -- --no-modify-path` | `$env:FLEXTUDIO_CLI_NO_MODIFY_PATH = '1'` |
| 알림 끄기 | `… \| FLEXTUDIO_CLI_NO_NOTIFY=1 bash` | `$env:FLEXTUDIO_CLI_NO_NOTIFY = '1'` |
| 다시 설치 | `… \| bash -s -- --force` | `$env:FLEXTUDIO_CLI_FORCE = '1'` |
| 묻지 않고 기본대로 | `… \| bash -s -- --yes` | `$env:FLEXTUDIO_CLI_YES = '1'` |
| 특정 버전 | `… \| bash -s -- --version 0.2.0` | `$env:FLEXTUDIO_CLI_VERSION = '0.2.0'` |

- PATH 설정은 `~/.zshrc` 같은 셸 설정 파일에 한 줄로 들어갑니다(Windows는 사용자 PATH). 줄 끝에 `# flextudio-cli PATH`가 붙습니다. 넣지 않았으면 `~/.flextudio-cli/bin/flextudio-cli` 전체 경로로 실행합니다.
- 설치 스크립트는 내려받은 파일이 같은 릴리스의 `SHA256SUMS`와 맞을 때만 설치합니다. 먼저 읽어 보려면 릴리스 페이지에서 `install.sh`나 `install.ps1`을 받아 열어 봅니다.

</details>

## 처음 시작하기

1. 작업 폴더에서 `claude`를 실행합니다. 이 폴더를 신뢰하는지 물으면 **Yes**를 선택합니다.
2. `플렉스튜디오 로그인해줘`라고 요청합니다.
3. 열린 브라우저 창에서 직접 로그인합니다. CLI는 비밀번호를 받지도 저장하지도 않습니다.
4. 워크스페이스 목록에서 테스트용 워크스페이스를 선택합니다. 나중에 `/workspace`로 바꿀 수 있습니다.
5. 만들고 싶은 화면을 요청합니다.

```
회원 목록 화면을 새로 만들어줘. 이름, 부서, 입사일을 보여 주고 이름으로 찾을 수 있게 해줘. 데이터는 예시로 먼저 넣어줘
```

**요청을 잘하는 방법**

- 한 번에 화면 하나씩 요청하면 확인하고 고치기 쉽습니다.
- 버튼마다 할 일, 필수 입력, 데이터 이름을 함께 적으면 다시 고치는 일이 줄어듭니다.
- 실제로 사용할 화면은 요구사항, 디자인, 연동 규격을 문서로 적어 `@파일 이름`으로 첨부합니다. 쓰는 방법은 [스펙 주도 개발(SDD)로 요청하기](https://docs.flextudio.com/flextudio/cli/advanced/spec)에 있습니다.

## 언제 확인을 묻나

중요한 것만 개발자가 선택하고, 허용한 범위 안에서는 끝까지 진행합니다.

- **처음 한 번**: 이미 있는 시나리오나 앱을 고칠 때 저장해도 되는지 묻습니다. 허용하면 그 시나리오의 저장, 체크인, 배포는 다시 묻지 않습니다. 새로 만들어 달라고 요청한 것은 그 요청을 허용으로 봅니다.
- **할 때마다**: 앱 사용자에게 바로 보이는 반영, 삭제, 허용 범위 변경, 페이지에서 스크립트 실행, 업데이트는 매번 확인창이 뜹니다.
- **"알아서 해"라고 해도** 기존 시나리오의 저장, 라이브 반영, 삭제, 호스팅까지 허용한 것으로 보지 않습니다.

| 작업 | 앱 사용자에게 |
|---|---|
| 저장, 체크인, 시나리오 배포, 새 API 배포 | 보이지 않습니다 |
| 앱 반영, 앱팩 패킹, 하단탭바·메뉴 적용, 시나리오 이름 변경 | 바로 바뀝니다 |
| 사용 중인 API 다시 배포, FlexSQL 다시 발행 | 바로 바뀝니다 (FlexSQL은 SQL Script Version이 0인 화면) |
| 웹 호스팅 파일 덮어쓰기, 삭제 | 다음에 열 때부터 바뀝니다 |

웹 호스팅을 "항상 허용"으로 선택했으면 이 작업 폴더에서 올린 파일은 다시 묻지 않고 덮어씁니다. 자세한 기준은 [실행 권한 확인하기](https://docs.flextudio.com/flextudio/cli/getting-started/permission)에 있습니다.

## 작업하는 동안

- 수정, 저장, 배포를 하는 동안에는 화면이 어두워지고 입력이 막힙니다. 작업이 끝나면 풀립니다.
- Claude Code가 작업하는 시나리오를 스튜디오에서 함께 수정하지 않습니다. 직접 입력한 내용이 같이 저장될 수 있습니다. 직접 고쳤다면 "내가 스크립트를 고쳤어"처럼 알려 줍니다.
- 확인이나 선택을 기다리는데 6초쯤 입력이 없으면 알림이 뜹니다(macOS · Windows). 누르면 답할 창으로 돌아갑니다.

## 작업 폴더

```
~/.flextudio-cli/       프로그램 · 에이전트 작업 파일 (Windows 는 %USERPROFILE%\.flextudio-cli)

작업 폴더/
├─ flextudio-cli        실행 파일 (Windows 는 flextudio-cli.cmd)
├─ CLAUDE.md · .claude/ Claude Code 지침 · 스킬 · 권한
├─ outputs/             화면설계서 · API 명세 · 보고서 같은 산출물
└─ .flextudio-cli/      이 폴더의 브라우저 로그인 · 테스트 케이스 · 허용 범위
```

- 다른 폴더도 작업 폴더로 쓰려면 그 폴더에서 `flextudio-cli init`을 실행합니다. 폴더 이름을 바꾸거나 옮긴 뒤에도 한 번 실행합니다.
- 작업 폴더마다 브라우저 창과 로그인이 따로입니다. 서로 다른 워크스페이스나 계정으로 동시에 작업하려면 폴더를 나눕니다.
- 한 폴더에서 Claude Code를 여러 개 열면 브라우저 창 하나를 함께 씁니다. 마지막 세션이 끝나면 창을 닫고, 로그인은 남겨 둡니다.
- 한 번 쓴 작업 폴더는 로그인을 지키려고 처음 쓴 브라우저로 계속 엽니다. 다른 브라우저를 쓰려면 새 작업 폴더를 만듭니다.
- `flextudio-cli list`로 작업 폴더 목록을, `flextudio-cli --json doctor`로 설치 상태를 확인합니다.

## 업데이트

Claude Code에 `최신으로 업데이트해줘`라고 요청하거나, 작업 폴더에서 직접 실행합니다.

```bash
flextudio-cli --json update --check     # 새 버전이 있는지만
flextudio-cli --json update             # 최신으로 (--version X.Y.Z 로 고정)
```

- 명령이 끝난 뒤 설치가 이어집니다. 1~2분 뒤 `flextudio-cli --version`으로 바뀐 것을 확인하고 Claude Code 세션을 새로 시작합니다.
- 프로그램이 한 곳에 있어 다른 작업 폴더도 함께 바뀝니다. 로그인, 상태, `outputs/`는 그대로입니다.
- 저장이나 배포가 진행 중인 작업 폴더가 있으면 업데이트하지 않습니다.
- `update`를 해도 버전이 그대로면 작업 폴더에서 설치 한 줄을 다시 실행합니다.

설치 한 줄을 다시 실행하면 지금 상태에 맞는 선택지가 나옵니다. 선택지마다 무엇이 바뀌는지는 [업데이트 및 삭제](https://docs.flextudio.com/flextudio/cli/appendix/update)에 있습니다.

## 삭제

작업 폴더에서 실행하고, 무엇을 지울지 고릅니다.

```bash
flextudio-cli uninstall
#   1) 이 폴더에서만 빼기 — 프로그램과 다른 작업 폴더는 그대로
#   2) 모두 지우기 — 모든 작업 폴더에서 빼고 프로그램과 PATH 줄도 지운다
#   3) 취소
```

`outputs/`와 직접 넣은 파일은 남습니다. 그 폴더의 로그인, 테스트 케이스, API 명세, 허용 범위, 백업은 함께 지워지고, "모두 지우기"는 에이전트 작업 파일도 지웁니다. 계속 쓸 것은 먼저 `outputs/`로 옮깁니다.

묻지 않고 하려면 `--here -y`(이 폴더만) 또는 `--all -y`(모두)를 붙입니다. PATH에 넣지 않았으면 `~/.flextudio-cli/bin/flextudio-cli uninstall`(Windows `%USERPROFILE%\.flextudio-cli\bin\flextudio-cli.cmd uninstall`)로 실행합니다.

## 잘 안 될 때

| 증상 | 할 일 |
|---|---|
| "로그인해 주세요"라고 하며 멈춤 | 브라우저 창에서 직접 로그인하고 "로그인했어"라고 입력합니다 |
| 화면이 어두워지고 눌리지 않음 | 작업 중입니다. 화면 아래에 표시된 작업이 끝날 때까지 기다립니다 |
| 앱에 반영했는데 안 보임 | 열려 있던 화면은 저절로 바뀌지 않습니다. "앱 새로 고쳐서 다시 봐줘"라고 요청합니다 |
| 브라우저 창이 이상함 | "브라우저 다시 띄워줘" 또는 "상태 점검해줘"라고 요청합니다 |
| 업데이트한 뒤 동작이 이상함 | Claude Code 세션을 새로 시작합니다 |

더 많은 경우는 [오류 해결 방법](https://docs.flextudio.com/flextudio/cli/appendix/troubleshooting)에 있습니다.

## 주의

- 저장, 체크인, 배포는 실제 서버에 반영됩니다. 디버거에서 누르는 버튼도 선택한 테넌트의 실제 데이터를 바꾸고, 메일이나 메시지를 보내는 버튼은 실제로 발송됩니다. 테스트에는 테스트용 테넌트를 연결합니다.
- 로그인 상태(쿠키)는 작업 폴더의 `.flextudio-cli/home`에 남습니다. 작업 폴더를 공유하거나 압축해서 전달하지 않습니다.
- 브라우저가 비밀번호 저장을 물으면 저장하지 않습니다. 저장하면 작업 폴더에 남습니다.
- 외부 API 키 같은 비밀값은 요청에 적지 않고 콘솔이나 스튜디오 화면에서 직접 입력합니다. 적으면 Claude 대화 기록에 남습니다.
- 브라우저가 켜져 있는 동안 같은 PC의 다른 프로그램이 디버깅 포트로 그 창에 접속할 수 있습니다. 공용 PC에서는 사용하지 않습니다.
- 사용 통계를 보내지 않습니다. 새 버전이 있는지만 하루에 한 번 GitHub에서 확인합니다(`FLEXTUDIO_CLI_NO_UPDATE_CHECK=1`이면 확인하지 않습니다).

## 라이선스

Apache-2.0. 상업적 사용, 수정, 재배포를 모두 할 수 있고, "있는 그대로" 제공하며 보증과 책임을 지지 않습니다.
원문은 묶음 안과 `~/.flextudio-cli/app/licenses/`의 `LICENSE`와 `NOTICE`에 있습니다.
