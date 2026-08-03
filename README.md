# BLUE SIGNAL — AI 어장 탐사 게임

위성 해수 데이터와 AI 어장 예측을 게임화한 정적 웹 애플리케이션입니다. HTML, CSS, JavaScript만 사용하므로 별도 설치나 서버가 필요 없습니다.

## 실행

`index.html` 파일을 웹 브라우저로 열면 바로 플레이할 수 있습니다.

## GitHub Pages 배포

1. 이 폴더의 파일을 새 GitHub 저장소의 최상위에 업로드합니다.
2. 저장소의 **Settings → Pages**로 이동합니다.
3. **Deploy from a branch**를 선택하고 `main` 브랜치의 `/(root)` 폴더를 선택합니다.
4. 저장하면 안내되는 주소에서 누구나 게임을 플레이할 수 있습니다.

게임의 상위 5개 항해 기록은 플레이어의 브라우저(LocalStorage)에 저장됩니다. 실제 전 세계 공용 순위표를 만들려면 Firebase, Supabase 같은 데이터베이스를 연결하면 됩니다.
