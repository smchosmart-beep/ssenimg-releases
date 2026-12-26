# 쎈img 릴리스

쎈img(사진 일괄 편집·카드뉴스, Windows 10/11 64비트) 설치 파일과 자동 업데이트 정보를 올리는 공개 저장소입니다.
프로그램 코드는 여기에 없습니다.

## 받기
[최신 릴리스](https://github.com/smchosmart-beep/ssenimg-releases/releases/latest)에서 받으세요.

- **처음 설치하거나 0.18.0 이하를 쓰는 PC:** `SsenImage-Setup-<버전>-x64.exe` (전체 설치본)
- **설치된 PC를 직접 업데이트:** `SsenImage-<버전>-small.exe` (작은 업데이트, 앱 코드만 바꿈)
- **0.19.0 이상:** 쎈img가 새 버전을 알려 줍니다. 오른쪽 아래 알림에서 [업데이트]를 누르세요.

## 사용 안내 영상
기능 소개와 **이메일 인증 방법**을 1분 40초로 정리했습니다.

(여기에 선생님이 영상을 첨부합니다)

재생이 안 되면 [영상 파일(MP4, 5MB)을 내려받아](https://github.com/smchosmart-beep/ssenimg-releases/raw/main/guide/ssenimg-guide.mp4) 보세요.

이메일 인증 순서:
1. 쎈img 오른쪽 위 [작업 보호 모드] 단추를 누릅니다. (인증한 뒤에는 이 단추가 [센스쿨 계정]으로 바뀝니다.)
2. `@senedu.kr` 메일 주소를 쓰고 [인증번호 받기]를 누릅니다.
3. [senedu.kr](https://senedu.kr)에 교사로 로그인해 **센스쿨메일**에서 인증번호 6자리를 확인합니다(10분 안에 입력).
4. 쎈img로 돌아와 숫자를 넣고 [인증하고 PC 등록]을 누릅니다.

## 자동 업데이트 정보
- `ssenimg-update.json` — 최신 버전·파일 크기·SHA-256을 담은 매니페스트. Ed25519 전자서명이 붙어 있고, 쎈img는 앱 안의 공개키로 서명을 확인한 뒤에만 업데이트합니다.
- 쎈img는 업데이트를 확인할 때 이 저장소에서 버전 정보만 받아 옵니다. 사진이나 개인정보는 보내지 않습니다.

## 게시 방법(관리용)
코드 저장소의 `scripts/release.cjs`가 서명한 파일을 `publish` 브랜치에 올리고 `publish` 작업(.github/workflows/publish.yml)을 실행합니다. 이 작업은 매니페스트 전자서명과 파일 크기·SHA-256을 확인한 뒤에만 릴리스를 만들고 `publish` 브랜치를 지웁니다.
