# Important

[**Important_Setup.exe 다운로드**](https://github.com/cheolhwanwang/Important-Downloads/releases/latest/download/Important_Setup.exe)

Windows 11 x64용 설치 파일입니다. 로그인 없이 받을 수 있습니다.

1. 설치 파일을 실행하세요. 처음에 인터넷으로 약 520MB를 내려받습니다. 디스크에 2GB 정도 여유 공간을 확보하세요.
2. 한국어 문자 인식 기능이 없으면 Windows에 추가할지 묻습니다. 건너뛰면 음성만 분석합니다.
3. 설치가 끝나면 Important가 열립니다. **Codex 연결됨**을 확인하세요. **ChatGPT 로그인**이 보이면 눌러서 브라우저에서 로그인하세요. 강의 녹화는 바탕 화면이나 시작 메뉴의 **Important**에서 시작하세요.

## PC 보관함에서 책 분석하기

1.5.0부터 Windows에 로그인하면 보관함에 자동으로 연결됩니다. Important 창은 닫아 두어도 됩니다.

1. 같은 PC의 브라우저에서 보관함의 **책 사진 확인**을 열고 사진 묶음을 선택하세요.
2. **Codex로 분석하기**를 누르세요. 브라우저에서 로컬 네트워크 접근을 요청하면 허용하세요. 직접 선택한 사진만 분석합니다.
3. 저장이 끝날 때까지 PC를 켜고 보관함 탭을 열어 두세요. 저장한 설명은 휴대폰에서도 볼 수 있습니다.

연결을 끄려면 Windows 알림 영역에서 Important 아이콘을 우클릭하고 **완전히 종료**를 선택하세요. 바로 다시 연결하려면 Important를 한 번 실행하세요. 자동 시작은 Windows 설정의 **앱 → 시작 프로그램**에서 끌 수 있습니다.

PC 강의 분석은 받아쓴 글과 화면에서 인식한 텍스트를, 책 분석은 보관함에서 선택한 사진을 OpenAI에 보냅니다. PC 분석에는 인터넷과 Codex에서 GPT-6.3 Astra를 쓸 수 있는 ChatGPT 계정이 필요합니다. [ChatGPT 구독 사용량](https://developers.openai.com/codex/pricing/)이 차감되며 한도를 넘기면 보유한 ChatGPT 크레딧이 사용될 수 있습니다. 휴대폰 즉시 분석과 보관함 추가 질문에는 별도로 API 크레딧이 사용됩니다.

다운로드가 중단되면 설치 파일을 다시 실행해 이어받을 수 있습니다. 설치 파일에는 코드 서명이 없습니다. [릴리스 내역](https://github.com/cheolhwanwang/Important-Downloads/releases)에서 버전별 SHA-256을 확인할 수 있습니다.

## 자동 업데이트

1.0.0을 사용 중이라면 Important를 닫고 위의 설치 파일을 한 번 실행하세요. 기존 설치본을 먼저 제거할 필요는 없습니다.

1.1.0부터 설치된 앱이 새 버전을 백그라운드에서 받아 다음 실행 때 적용합니다. 1.5.0부터는 다음 Windows 로그인 때나 **완전히 종료**한 뒤 다시 실행할 때 적용됩니다. 강의 분석 중에는 재시작하지 않습니다. 릴리스의 Important.update 파일은 앱이 자동으로 확인합니다.
