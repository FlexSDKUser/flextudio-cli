# flextudio-cli

Flextudio 스튜디오·콘솔·디버거를 실제 Chrome 창에서 다루는 에이전트용 CLI 입니다.
로그인은 사람이 창에서 직접 하고, 에이전트(Claude Code 등)는 그 창에서 화면을 만들고 고치고 확인합니다.
CLI 는 비밀번호를 받지도 저장하지도 않습니다.

이 저장소는 배포 전용입니다 — 릴리스 파일과 설치 스크립트만 있습니다.

## 필요한 것

- macOS · Linux · Windows 10 이상, Google Chrome (Windows 는 없으면 Edge)
- Python 3.10 이상 또는 uv — 둘 다 없으면 설치 스크립트가 uv 를 설치 폴더 안에 받습니다
- Node 18 이상 (스크립트 검사기)
- Windows 에서 Claude Code 로 쓰면 Git for Windows

## 설치

설치할 폴더를 만들고 그 안에서 실행합니다. **그 폴더 안에만** 설치되고, 폴더 밖에는 아무것도 쓰지 않습니다.

macOS · Linux:

```bash
mkdir -p ~/flextudio && cd ~/flextudio
curl -fsSL https://github.com/FlexSDKUser/flextudio-cli/releases/latest/download/install.sh | bash
```

Windows (PowerShell, 짧은 경로 권장):

```powershell
mkdir C:\flextudio; cd C:\flextudio
iex ([Text.Encoding]::UTF8.GetString((iwr -useb https://github.com/FlexSDKUser/flextudio-cli/releases/latest/download/install.ps1).RawContentStream.ToArray()))
```

특정 버전: macOS·Linux 는 `… | bash -s -- --version 0.0.1`, Windows 는 먼저 `$env:FLEXTUDIO_CLI_VERSION = '0.0.1'`.

설치 스크립트는 받은 묶음을 같은 릴리스의 `SHA256SUMS` 로 확인한 뒤에만 설치합니다.
스크립트를 먼저 읽어 보려면 릴리스 페이지에서 `install.sh` · `install.ps1` 을 받아 열어 봅니다.

동기화 폴더(OneDrive · iCloud Drive · Google Drive · Dropbox 등) 안에는 설치되지 않습니다 — 로그인 프로필이 클라우드로 올라가고, 동기화가 파일을 잠가 깨지기 때문입니다.

## 설치한 폴더

```
flextudio-cli        실행 (Windows 는 flextudio-cli.cmd)
CLAUDE.md · .claude/ Claude Code 지침·스킬·권한
outputs/             화면설계서·API 명세·보고서·내보낸 메타 같은 산출물 (목록 outputs/_index.md 는 자동)
.flextudio-cli/      프로그램 · 브라우저 프로필(로그인) · 상태 · 작업 파일(14일 뒤 정리)
```

## 쓰기

Claude Code 로:

```bash
cd ~/flextudio
claude          # 처음 한 번 '이 폴더를 신뢰하는지' 확인이 뜨면 Yes
```

그다음 말로 시킵니다. 예: "flextudio 로그인부터 해 줘", "○○ 시나리오에 회원 목록 화면을 만들어 줘".
서버에 쓰는 작업(저장·배포 등)과 업데이트는 실행 전에 Claude Code 가 확인을 묻습니다.

직접:

```bash
./flextudio-cli --json browser start
./flextudio-cli --json doctor
```

## 업데이트

```bash
./flextudio-cli --json update --check     # 새 버전이 있는지만
./flextudio-cli --json update             # 최신으로 (--version X.Y.Z 로 고정)
```

명령이 끝난 뒤 새 버전 설치가 이어집니다. 로그인·상태·`outputs/` 는 그대로입니다. 끝나면 Claude Code 세션을 새로 엽니다.
서버 작업이 도는 중이면 업데이트하지 않습니다. `doctor` 도 하루 한 번 새 버전을 알려 줍니다 (`FLEXTUDIO_CLI_NO_UPDATE_CHECK=1` 이면 묻지 않음).

## 지우기

```bash
cd ~/flextudio && ./.flextudio-cli/app/uninstall.sh        # Windows: .\.flextudio-cli\app\uninstall.cmd
```

브라우저를 닫고 설치한 것만 지웁니다. `outputs/` 와 폴더 안의 다른 파일은 남깁니다.

## 주의

- 로그인은 사람이 창에서 직접 합니다. CLI 는 비밀번호를 받지도 저장하지도 않습니다.
- Chrome 이 비밀번호 저장을 물으면 저장하지 않습니다. 저장하면 설치 폴더의 브라우저 프로필에 남습니다.
- 로그인 상태(쿠키)는 설치 폴더의 `.flextudio-cli/home` 에 남습니다. 폴더를 남과 공유하거나 압축해 넘기지 말고, 다 쓰면 창에서 로그아웃하거나 지웁니다.
- 브라우저가 켜져 있는 동안 같은 PC 의 다른 프로그램이 디버깅 포트로 그 창에 붙을 수 있습니다. 공용 PC 에서는 쓰지 않습니다.
- 저장·체크인·배포는 실제 서버에 반영됩니다. 시험은 시험용 앱·시나리오에서 합니다.
- 외부 API 키 같은 비밀값을 명령에 넣으면 Claude 대화 기록에 남습니다. 스튜디오 화면에서 직접 넣습니다.
- 사용 통계를 보내지 않습니다. 새 버전 확인만 하루 한 번 GitHub 에 묻습니다.

## 라이선스

Apache-2.0 — 상업적 사용·수정·재배포를 모두 할 수 있고, "있는 그대로" 제공하며 보증·책임을 지지 않습니다.
원문은 묶음 안과 설치 폴더 `.flextudio-cli/app/licenses/` 의 `LICENSE` · `NOTICE` 에 있습니다.
