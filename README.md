# NHK Radio News

PowerShell에서 `python app.py`를 실행하고 [학습 페이지](http://127.0.0.1:8765/)를 엽니다. Python 표준 라이브러리만 사용합니다.

## Render 배포

- Build Command `python -m py_compile app.py`
- Start Command `python app.py`
- 환경 변수 `NHK_ACCESS_PASSWORD`에 이 앱 전용 비밀번호를 설정합니다. 배포 URL의 로그인 창에서 사용자 이름 `nhk`와 이 비밀번호를 입력합니다.

지정된 오전 9시 방송은 로컬 MP3가 있으면 해당 파일을 쓰고, 없으면 NHK에서 가져옵니다. 다른 방송은 JST 기준 시간대를 고르고 **RSS에서 불러오기**를 누릅니다. 목록에 있는 해당 시간대의 첫 뉴스를 불러옵니다.

**MP3 to TXT**를 누르면 현재 방송의 MP3를 가져와 브라우저에서 일본어로 전사합니다. 결과는 같은 페이지에서 바로 읽거나 수정할 수 있습니다. MP3 파일을 따로 저장하려면 **Download**를 사용합니다. 첫 전사에는 모델을 내려받을 인터넷 연결이 필요합니다. 음성 전사에 Render나 API 키는 필요 없습니다.

전사 전용 `transcribe.html`은 Chrome이나 Edge에서 직접 열 수 있으며, TXT 열기·복사·다운로드도 지원합니다. 메인 페이지의 RSS 조회와 MP3 다운로드는 `app.py`가 처리합니다.
