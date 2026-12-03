# 내 앱 모음

내가 만든 앱을 한곳에 모아 두는 폴더입니다.

각 앱의 실제 코드는 이 폴더에 넣지 않습니다. 앱마다 따로 GitHub 저장소를 만들고, 여기에는 짧은 소개와 링크만 적습니다. 이렇게 하면 Streamlit 같은 곳에 배포하기가 더 쉽습니다.

비밀키, 비밀번호, 데이터베이스 주소는 이곳에 적지 마세요.

## 앱 목록

| 앱 이름 | 한 줄 설명 | 상태 | 기술 | 코드 | 실행 링크 |
| --- | --- | --- | --- | --- | --- |
| [자격잇다](apps/jagyeokitda/APP.md) | 딱 맞춤 자격증을 추천해주는 앱 | 배포 중 | Streamlit+Supabase | [저장소](https://github.com/sjm-7086/jagyeokitda2) | [실행하기](https://jagyeokitda2-bevu6yug9ddizsownqg5ml.streamlit.app/) |

## 새 앱 넣는 방법

1. `_template` 폴더를 복사해서 `apps` 안에 붙여 넣습니다.
2. 복사한 폴더 이름을 앱 이름에 맞게 바꿉니다. 예: `apps/my-new-app`
3. 그 안의 `APP.md`를 열고, 빈칸을 채웁니다. 모르는 내용은 비워 두거나 `확인 안 됨`이라고 적습니다.
4. 이 파일(`README.md`)의 위 표에 한 줄을 추가합니다. 앱 이름, 한 줄 설명, 상태, 기술, 코드, 실행 링크를 적습니다.

Windows에서 폴더를 복사하려면, `_template` 폴더를 오른쪽 클릭한 뒤 복사하고, `apps` 폴더 안에서 붙여 넣은 다음 이름을 바꾸면 됩니다.

GitHub 웹 페이지에서 올릴 때는 **Add file > Upload files**를 씁니다. 폴더째로 끌어다 놓을 수 있습니다. `.gitignore`처럼 점(.)으로 시작하는 파일은 끌어다 넣기가 안 될 수 있으니, 그때는 **Add file > Create new file**로 파일 이름을 만들고 내용을 붙여 넣으면 됩니다.
