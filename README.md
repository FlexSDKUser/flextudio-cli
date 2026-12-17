# flextudio-cli

Flextudio 스튜디오·콘솔·디버거를 실제 Chrome 창에서 다루는 에이전트용 CLI 입니다.
로그인은 사람이 창에서 직접 하고, 에이전트(Claude Code 등)는 그 창에서 화면을 만들고 고치고 확인합니다.
CLI 는 비밀번호를 받지도 저장하지도 않습니다.

이 저장소는 배포 전용입니다 — 릴리스 파일과 설치 스크립트만 있습니다.

## 필요한 것

- macOS · Linux · Windows 10 이상, Google Chrome (Windows 는 없으면 Edge)
- Python 3.10 이상 또는 uv — 둘 다 없으면 설치 스크립트가 uv 를 프로그램 폴더 안에 받습니다
- Node 18 이상 (스크립트 검사기)
- Windows 에서 Claude Code 로 쓰면 Git for Windows

## 설치

작업할 폴더에서 실행합니다. 프로그램은 홈의 `~/.flextudio-cli`(Windows `%USERPROFILE%\.flextudio-cli`) **한 곳에** 설치되고, 실행한 폴더는 작업 폴더가 됩니다.
어디서든 `flextudio-cli` 로 부를 수 있게 셸 설정(`~/.zshrc` 등)에 PATH 한 줄을 넣습니다 (Windows 는 사용자 PATH). 새 터미널부터 적용됩니다.
넣지 않으려면 `… | bash -s -- --no-modify-path`(Windows 는 먼저 `$env:FLEXTUDIO_CLI_NO_MODIFY_PATH = '1'`) — 그때는 `~/.flextudio-cli/bin/flextudio-cli` 전체 경로로 씁니다.
이 둘과 그 한 줄 밖에는 아무것도 쓰지 않습니다.

macOS · Linux:

```bash
curl -fsSL https://github.com/FlexSDKUser/flextudio-cli/releases/latest/download/install.sh | bash
```

Windows (PowerShell, 짧은 경로 권장):

```powershell
iex ([Text.Encoding]::UTF8.GetString((iwr -useb https://github.com/FlexSDKUser/flextudio-cli/releases/latest/download/install.ps1).RawContentStream.ToArray()))
```

특정 버전: macOS·Linux 는 `… | bash -s -- --version 0.0.3`, Windows 는 먼저 `$env:FLEXTUDIO_CLI_VERSION = '0.0.3'`.

다른 폴더도 작업 폴더로 쓰려면 그 폴더에서 `flextudio-cli init` 을 실행합니다.
작업 폴더마다 브라우저 창·로그인이 따로라 여러 폴더를 함께 쓸 수 있습니다. 홈 폴더 자체에서 실행하면 프로그램만 설치합니다 — 작업할 폴더를 따로 만들어 그 안에서 init 합니다.

이미 설치되어 있는데 설치 한 줄을 다시 실행하면, 판과 그 폴더를 보고 고르게 합니다.

| 실행한 폴더 | 프로그램이 최신 | 프로그램이 예전 판 |
|---|---|---|
| 이미 작업 폴더 | '이미 설치되어 있다' 알리고 끝 | 업데이트 / 취소 |
| 다른 폴더 | 여기도 설치 / 취소 | 여기도 설치(지금 판) / 업데이트하고 여기도 설치 / 취소 |

다시 설치하려면 `… | bash -s -- --force`(Windows 는 먼저 `$env:FLEXTUDIO_CLI_FORCE = '1'`), 묻지 않고 기본대로 하려면 `--yes`(`$env:FLEXTUDIO_CLI_YES = '1'`).

설치 스크립트는 받은 묶음을 같은 릴리스의 `SHA256SUMS` 로 확인한 뒤에만 설치합니다.
스크립트를 먼저 읽어 보려면 릴리스 페이지에서 `install.sh` · `install.ps1` 을 받아 열어 봅니다.

동기화 폴더(OneDrive · iCloud Drive · Google Drive · Dropbox 등) 안에는 설치되지 않습니다 — 로그인 프로필이 클라우드로 올라가고, 동기화가 파일을 잠가 깨지기 때문입니다.

## 설치하면 생기는 것

```
~/.flextudio-cli/    프로그램 · flextudio-cli 명령(bin/) · 작업 파일(sessions/연/월/일/, 14일 뒤 정리)
셸 설정             PATH 한 줄 (끝에 '# flextudio-cli PATH' — 모두 지우기가 뺀다)

작업 폴더
flextudio-cli        실행 (Windows 는 flextudio-cli.cmd)
CLAUDE.md · .claude/ Claude Code 지침·스킬·권한
outputs/             화면설계서·API 명세·보고서·내보낸 메타 같은 산출물 (목록 outputs/_index.md 는 자동)
.flextudio-cli/      이 폴더의 브라우저 프로필(로그인) · 상태
```

## 쓰기

작업 폴더에서 Claude Code 로:

```bash
claude          # 처음 한 번 '이 폴더를 신뢰하는지' 확인이 뜨면 Yes
```

그다음 말로 시킵니다. 예: "flextudio 로그인부터 해 줘", "○○ 시나리오에 회원 목록 화면을 만들어 줘".
서버에 쓰는 작업(저장·배포 등)과 업데이트는 실행 전에 Claude Code 가 확인을 묻습니다.

직접:

```bash
flextudio-cli --json browser start     # 작업 폴더 안에서는 ./flextudio-cli 와 같다
flextudio-cli --json doctor
flextudio-cli list                     # 작업 폴더 목록 (어디서든)
```

## 업데이트

```bash
flextudio-cli --json update --check     # 새 버전이 있는지만
flextudio-cli --json update             # 최신으로 (--version X.Y.Z 로 고정)
```

작업 폴더 안에서 실행합니다. 명령이 끝난 뒤 새 버전 설치가 이어집니다. 프로그램이 한 곳이라 init 한 다른 작업 폴더도 함께 바뀝니다. 로그인·상태·`outputs/` 는 그대로입니다. 끝나면 Claude Code 세션을 새로 엽니다.
0.0.2 까지(폴더마다 설치)는 아직 `flextudio-cli` 명령이 없으니 작업 폴더에서 `./flextudio-cli --json update` 로 올립니다. 이때 이 구조로 옮깁니다 — 폴더 안 프로그램만 지우고 로그인·상태·`outputs/`·작업 파일은 남깁니다.
어느 작업 폴더에서든 서버 작업이 도는 중이면 업데이트하지 않습니다. `doctor` 도 하루 한 번 새 버전을 알려 줍니다 (`FLEXTUDIO_CLI_NO_UPDATE_CHECK=1` 이면 묻지 않음).

## 지우기

작업 폴더에서 실행하고, 무엇을 지울지 고릅니다.

```bash
flextudio-cli uninstall
#   1) 이 폴더에서만 빼기 — 프로그램·다른 작업 폴더는 그대로
#   2) 모두 지우기 — 작업 폴더에서 모두 빼고 프로그램(~/.flextudio-cli)과 셸 설정의 PATH 줄도 지운다
#   3) 취소
```

PATH 에 넣지 않았다면 `~/.flextudio-cli/bin/flextudio-cli uninstall`(Windows `%USERPROFILE%\.flextudio-cli\bin\flextudio-cli.cmd uninstall`). 묻지 않고 하려면 `--here -y` 또는 `--all -y`.
브라우저를 닫고 넣은 것만 지웁니다. `outputs/` 와 폴더 안의 다른 파일은 남깁니다.

## 주의

- 로그인은 사람이 창에서 직접 합니다. CLI 는 비밀번호를 받지도 저장하지도 않습니다.
- Chrome 이 비밀번호 저장을 물으면 저장하지 않습니다. 저장하면 작업 폴더의 브라우저 프로필에 남습니다.
- 로그인 상태(쿠키)는 작업 폴더의 `.flextudio-cli/home` 에 남습니다. 폴더를 남과 공유하거나 압축해 넘기지 말고, 다 쓰면 창에서 로그아웃하거나 지웁니다.
- 브라우저가 켜져 있는 동안 같은 PC 의 다른 프로그램이 디버깅 포트로 그 창에 붙을 수 있습니다. 공용 PC 에서는 쓰지 않습니다.
- 저장·체크인·배포는 실제 서버에 반영됩니다. 시험은 시험용 앱·시나리오에서 합니다.
- 외부 API 키 같은 비밀값을 명령에 넣으면 Claude 대화 기록에 남습니다. 스튜디오 화면에서 직접 넣습니다.
- 사용 통계를 보내지 않습니다. 새 버전 확인만 하루 한 번 GitHub 에 묻습니다.

## 라이선스

Apache-2.0 — 상업적 사용·수정·재배포를 모두 할 수 있고, "있는 그대로" 제공하며 보증·책임을 지지 않습니다.
원문은 묶음 안과 `~/.flextudio-cli/app/licenses/` 의 `LICENSE` · `NOTICE` 에 있습니다.
