# NHK Radio News

PowerShell에서 `python app.py`를 실행하고 [학습 페이지](http://127.0.0.1:8765/)를 엽니다. Python 표준 라이브러리만 사용합니다.

## Render 배포

- Build Command `python -m py_compile app.py`
- Start Command `python app.py`
- 환경 변수 `NHK_ACCESS_PASSWORD`에 이 앱 전용 비밀번호를 설정합니다. 배포 URL의 로그인 창에서 사용자 이름 `nhk`와 이 비밀번호를 입력합니다.
- STT를 사용하려면 Render 환경 변수에 `OPENAI_API_KEY`를 추가합니다.

지정된 오전 9시 방송은 로컬 MP3가 있으면 해당 파일을 쓰고, 없으면 NHK에서 가져옵니다. 다른 방송은 JST 기준 시간대를 고르고 **RSS에서 불러오기**를 누릅니다. 목록에 있는 해당 시간대의 첫 뉴스를 불러옵니다.

**STT 및 학습 자료 생성**을 사용하려면 서버를 실행하는 PowerShell 세션에 `OPENAI_API_KEY` 환경 변수를 설정합니다. 버튼을 누르면 선택한 뉴스 오디오가 STT용으로, 전사 결과가 학습 자료 생성용으로 OpenAI API에 전송됩니다. 키는 브라우저로 전달하지 않습니다. 재생과 MP3 다운로드에는 API 키가 필요 없습니다.
