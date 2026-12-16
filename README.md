# 댄비스 설치 파일

댄비스는 Windows 바탕화면에 사는 업무 비서 펫입니다.
슬랙과 메일에서 내가 할 일을 모아 할일 보드에 올리고, 답장 초안과 처리 순서를 도와줍니다.
여기에는 설치 파일과 업데이트 정보만 있습니다. 앱은 이 저장소의 최신 릴리스에서 새 버전을 받습니다.

## 설치 순서

Claude Code 설치와 로그인을 먼저 하고, 댄비스는 그다음에 설치해요.
(댄비스를 먼저 켜 두었다면 트레이 > 끝내기로 끄고 시작 메뉴에서 다시 켜요.)

1. Claude Code 설치
   - PowerShell(관리자 아님)에서 `winget install Anthropic.ClaudeCode`
   - winget 이 안 되면 같은 PowerShell 에서 `irm https://claude.ai/install.ps1 | iex`
   - 설치 뒤 `claude` 를 못 찾는다고 하면 PowerShell 을 새로 열어 다시 해 봐요.
     그래도 안 되면 Windows 에서 로그아웃했다가 다시 로그인해요.
2. Claude Code 로그인
   - 새 PowerShell 에서 `claude` 입력 > Claude 계정(구독)으로 로그인 > 회사 계정
3. claude.ai > 설정 > 커넥터에서 Slack, Microsoft 365 연결
4. 오른쪽 Releases 의 최신 릴리스에서 `danvis_버전_x64-setup.exe` 를 받아 실행
   - "Windows의 PC 보호" 창이 뜨면 [추가 정보] > [실행]
   - "스마트 앱 컨트롤이 앱을 차단했습니다" 창이 뜨면 시작 메뉴에서 "스마트 앱 컨트롤"을 검색해 끄고 설치 파일을 다시 실행
     (회사 PC 의 보안 기준은 관리자에게 먼저 확인)
5. 첫 실행 마법사 ② 준비물 점검
   - Claude Code 설치, 로그인, 슬랙 커넥터, Microsoft 365 커넥터, 안전장치가 모두 초록이어야 다음으로 넘어가요(Codex 는 선택).
   - 빨간 칸은 안내대로 한 뒤 [다시 확인]을 눌러요. 댄비스를 다시 켤 필요는 없어요.
6. 업데이트: 앱에 [업데이트]가 뜨면 누르기
