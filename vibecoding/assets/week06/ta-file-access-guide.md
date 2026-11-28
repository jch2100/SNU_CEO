# 조교용: Codex 파일 접근 오류 대처 (Windows)

2026-11-28 강사 PC에서 Codex로 검증한 결과입니다. 수강생 PC에서 같은 오류가 나는지는 아직 확인하지 않았습니다.

## 증상
스킬이 `자료` 폴더나 양식 파일을 열지 못하고, 아래와 같은 오류 문구를 보여줍니다.
`helper_sandbox_lock_failed … SetNamedSecurityInfoW sandbox dir failed: 5`

## 원인
Codex의 보호 모드(AI가 작업 폴더 밖을 건드리지 못하게 막는 설정)가 `%USERPROFILE%\.codex\.sandbox-bin` 폴더의 권한을 바꾸려다 Windows에서 거부당했습니다.

## 대처 순서
1. 데스크톱 앱에서 입력창 위에 **Set up Agent sandbox → Set up** 안내가 보이면 먼저 그것을 누릅니다.
2. 그래도 같은 오류가 나면 Codex를 완전히 종료합니다.
3. 메모장으로 `%USERPROFILE%\.codex\config.toml` 파일을 엽니다. 아래 두 줄을 넣고 저장한 뒤 Codex를 다시 켭니다. `[features]`가 이미 있으면 그 아래에 둘째 줄만 넣습니다.
   ```
   [features]
   prefer_mxc = true
   ```
4. 그래도 안 되고 회사 보안 정책이 허용하면, 같은 파일에 아래 두 줄을 넣고 다시 켭니다. 수업이 끝나면 지웁니다.
   ```
   [windows]
   sandbox = "unelevated"
   ```
5. 다시 켠 뒤 `$my-service-start 이어서`를 입력하면 하던 곳부터 이어집니다.

강사 PC에서는 3번과 4번 모두 작업 폴더의 파일을 읽고 쓰는 것까지 확인했습니다.

출처: OpenAI Windows 격리 설정 안내 https://learn.chatgpt.com/docs/windows/windows-sandbox
