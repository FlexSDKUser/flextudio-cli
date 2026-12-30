# flextudio-cli

Claude Code 에 말로 시켜 Flextudio 화면을 만들고, 고치고, 확인하는 도구입니다.
실제 브라우저 창에서 스튜디오·콘솔·디버거를 다루므로 무엇을 하고 있는지 눈으로 볼 수 있습니다.
로그인은 사람이 그 창에서 직접 합니다. CLI 는 비밀번호를 받지도 저장하지도 않습니다.

이 저장소에는 설치 파일과 안내만 있습니다.

## 필요한 것

- macOS · Linux · Windows 10 이상, 인터넷 연결 (처음 설치할 때 약 50MB 를 받습니다)
- Flextudio 계정과 작업할 워크스페이스 권한
- Claude Code — Windows 에서는 Git for Windows 도 함께 설치합니다
- 브라우저 — Chrome · Edge · Whale · Brave · Vivaldi · Chromium 가운데 하나. 기본 브라우저로 열고, 기본이 Safari · Firefox 면 설치된 Chrome 등을 대신 씁니다
- Python 3.10 이상 또는 uv — 둘 다 없으면 설치 스크립트가 uv 를 프로그램 폴더 안에 받습니다

Node 는 따로 설치하지 않아도 됩니다. 함께 설치되는 것을 씁니다.

## 설치

작업할 폴더에서 실행합니다.

macOS · Linux:

```bash
curl -fsSL https://github.com/FlexSDKUser/flextudio-cli/releases/latest/download/install.sh | bash
```

Windows (PowerShell, 짧은 경로 권장):

```powershell
iex ([Text.Encoding]::UTF8.GetString((iwr -useb https://github.com/FlexSDKUser/flextudio-cli/releases/latest/download/install.ps1).RawContentStream.ToArray()))
```

프로그램은 홈의 `~/.flextudio-cli`(Windows `%USERPROFILE%\.flextudio-cli`) 한 곳에 설치되고, 실행한 폴더는 작업 폴더가 됩니다.
설치 스크립트는 받은 묶음을 같은 릴리스의 `SHA256SUMS` 와 맞춰 본 뒤에만 설치합니다. 먼저 읽어 보려면 릴리스 페이지에서 `install.sh` · `install.ps1` 을 받아 열어 봅니다.

OneDrive · iCloud Drive · Google Drive · Dropbox 처럼 동기화되는 폴더는 쓰지 않습니다. 로그인 정보가 클라우드로 올라가고 파일이 잠겨 깨집니다. 설치가 알아채면 멈추지만 모두 알아채지는 못합니다.

## 처음 시작하기

1. 작업 폴더에서 `claude` 를 실행합니다. '이 폴더를 신뢰하는지' 물으면 Yes 를 고릅니다.
2. "flextudio 로그인부터 해 줘" 라고 말합니다.
3. 열린 브라우저 창에서 직접 로그인합니다.
4. 에이전트가 보여 주는 목록에서 작업할 워크스페이스를 고릅니다.
5. 하고 싶은 일을 말합니다. 예: "회원 목록 화면을 새로 만들어 줘. 이름·부서·입사일을 보여 주고, 이름으로 찾을 수 있게."

흐름(스텝과 이동) · 필드(이름·타입·필수) · 데이터 출처(예시 데이터인지 서비스인지) · 버튼마다 할 일을 함께 적으면 한 번에 맞게 만듭니다.
워크스페이스는 나중에 `/workspace` 로 바꿉니다.

## 언제 확인을 묻나

- **처음 한 번** — 이미 있는 시나리오나 앱을 고칠 때, 거기에 저장해도 되는지 묻습니다. 허락하면 그 시나리오·앱 안에서는 저장·체크인·배포를 다시 묻지 않고 합니다. 새로 만들어 달라고 한 것은 그 말을 허락으로 봅니다.
- **할 때마다** — 앱 사용자에게 바로 보이는 반영(라이브), 지우기, 허락 범위 바꾸기, 페이지에서 스크립트 실행, 업데이트는 Claude Code 확인창이 매번 뜹니다.

확인이나 선택을 기다리는 동안 다른 일을 하고 있으면 6초쯤 뒤 알림이 뜨고, 누르면 답할 창으로 돌아갑니다(macOS · Windows). macOS 는 설치할 때 'flextudio-cli 알림' 을 허용할지 묻습니다.

## 설치하면 생기는 것

```
~/.flextudio-cli/     프로그램 · flextudio-cli 명령(bin/) · 에이전트 작업 파일(sessions/, 14일 뒤 지움)

작업 폴더
  flextudio-cli         실행 파일 (Windows 는 flextudio-cli.cmd)
  CLAUDE.md · .claude/  Claude Code 지침 · 스킬 · 권한
  outputs/              화면설계서 · API 명세 · 보고서 같은 산출물
  .flextudio-cli/       이 폴더의 브라우저 로그인 · 상태
```

어디서든 `flextudio-cli` 로 부를 수 있게 `~/.zshrc` 같은 셸 설정 파일에 PATH 한 줄을 넣습니다(Windows 는 사용자 PATH). 줄 끝에 `# flextudio-cli PATH` 가 붙고, 새 터미널부터 적용됩니다.

넣고 싶지 않으면 설치할 때 정합니다. 다음 업데이트도 이 선택을 따릅니다.

| 끄는 것 | macOS · Linux | Windows (설치 한 줄보다 먼저) |
|---|---|---|
| PATH 한 줄 | `… \| bash -s -- --no-modify-path` | `$env:FLEXTUDIO_CLI_NO_MODIFY_PATH = '1'` |
| 알림 | `… \| FLEXTUDIO_CLI_NO_NOTIFY=1 bash` | `$env:FLEXTUDIO_CLI_NO_NOTIFY = '1'` |

PATH 에 넣지 않았으면 `~/.flextudio-cli/bin/flextudio-cli` 전체 경로로 씁니다.

## 작업 폴더 더하기

다른 폴더에서도 쓰려면 그 폴더에서 `flextudio-cli init` 을 실행합니다. 폴더 이름을 바꾸거나 옮긴 뒤에도 한 번 실행합니다.

- 작업 폴더마다 브라우저 창과 로그인이 따로입니다. 동시에 여러 일을 하려면 폴더를 나눕니다.
- 한 폴더에서 Claude Code 를 여러 개 열면 브라우저 창 하나를 함께 씁니다. 마지막 세션이 끝나면 창을 닫고, 로그인은 남겨 둡니다.
- 한 번 쓴 작업 폴더는 로그인을 지키려고 처음 쓴 브라우저로 계속 엽니다. 다른 브라우저를 쓰려면 새 작업 폴더를 만듭니다.

터미널에서 직접 부를 수도 있습니다.

```bash
flextudio-cli --json browser start     # 작업 폴더 안에서
flextudio-cli --json doctor            # 설치 상태 점검
flextudio-cli list                     # 작업 폴더 목록 (어디서든)
```

## 업데이트

```bash
flextudio-cli --json update --check     # 새 버전이 있는지만
flextudio-cli --json update             # 최신으로 (--version X.Y.Z 로 고정)
```

작업 폴더 안에서 실행합니다. 명령이 끝난 뒤 새 버전 설치가 이어집니다. 프로그램이 한 곳이라 다른 작업 폴더도 함께 바뀌고, 로그인·상태·`outputs/` 는 그대로입니다. 끝나면 Claude Code 세션을 새로 엽니다.
어느 작업 폴더에서든 서버에 쓰는 중이면 업데이트하지 않습니다. `doctor` 가 하루 한 번 새 버전을 알려 줍니다(`FLEXTUDIO_CLI_NO_UPDATE_CHECK=1` 이면 묻지 않음).

`update` 를 해도 버전이 그대로면 작업 폴더에서 설치 한 줄을 다시 실행합니다. 로그인·상태·`outputs/` 는 그때도 그대로입니다.

설치 한 줄을 다시 실행하면 지금 상태를 보고 고르게 합니다.

| 실행한 폴더 | 이미 최신 | 새 버전이 있음 |
|---|---|---|
| 작업 폴더 | 알리고 끝 | 업데이트 / 취소 |
| 다른 폴더 | 여기도 설치 / 취소 | 여기도 설치(지금 버전) / 업데이트하고 여기도 설치 / 취소 |
| 홈 폴더 | 알리고 끝 | 프로그램만 업데이트 / 취소 |

- 다시 설치: `… | bash -s -- --force` (Windows 는 먼저 `$env:FLEXTUDIO_CLI_FORCE = '1'`)
- 묻지 않고 기본대로: `… | bash -s -- --yes` (`$env:FLEXTUDIO_CLI_YES = '1'`)
- 특정 버전: `… | bash -s -- --version 0.2.0` (`$env:FLEXTUDIO_CLI_VERSION = '0.2.0'`)

## 지우기

작업 폴더에서 실행하고, 무엇을 지울지 고릅니다.

```bash
flextudio-cli uninstall
#   1) 이 폴더에서만 빼기 — 프로그램과 다른 작업 폴더는 그대로
#   2) 모두 지우기 — 모든 작업 폴더에서 빼고 프로그램과 PATH 줄도 지운다
#   3) 취소
```

`outputs/` 와 사용자가 둔 파일은 남습니다. 그 폴더의 로그인, 저장한 테스트 케이스·API 명세·허락 범위·백업은 함께 지워지고, '모두 지우기' 는 에이전트 작업 파일도 지웁니다. 남길 것은 먼저 `outputs/` 로 옮깁니다.
묻지 않고 하려면 `--here -y` 또는 `--all -y`. PATH 에 넣지 않았으면 `~/.flextudio-cli/bin/flextudio-cli uninstall`(Windows `%USERPROFILE%\.flextudio-cli\bin\flextudio-cli.cmd uninstall`).

## 주의

- 저장·체크인·배포는 실제 서버에 반영됩니다. 디버거에서 누르는 버튼도 고른 테넌트의 실제 데이터를 바꿀 수 있습니다. 처음에는 시험용 앱·시나리오로 해 봅니다.
- 로그인 상태(쿠키)는 작업 폴더의 `.flextudio-cli/home` 에 남습니다. 폴더를 공유하거나 압축해 넘기지 말고, 다 쓰면 창에서 로그아웃하거나 지웁니다.
- 브라우저가 비밀번호 저장을 물으면 저장하지 않습니다. 저장하면 작업 폴더의 브라우저 프로필에 남습니다.
- 브라우저가 켜져 있는 동안 같은 PC 의 다른 프로그램이 디버깅 포트로 그 창에 붙을 수 있습니다. 공용 PC 에서는 쓰지 않습니다.
- 외부 API 키 같은 비밀값을 말로 알려 주면 Claude 대화 기록에 남습니다. 스튜디오 화면에서 직접 넣습니다.
- 사용 통계를 보내지 않습니다. 새 버전 확인만 하루 한 번 GitHub 에 묻습니다.

## 라이선스

Apache-2.0 — 상업적 사용·수정·재배포를 모두 할 수 있고, "있는 그대로" 제공하며 보증·책임을 지지 않습니다.
원문은 묶음 안과 `~/.flextudio-cli/app/licenses/` 의 `LICENSE` · `NOTICE` 에 있습니다.
