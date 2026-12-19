# Claude 작업 규칙

## 커밋·PR에 Claude 흔적 남기지 않기

- 커밋하기 전에 저장소의 git 사용자를 dean으로 맞춘다(클라우드 세션은 Claude로 시작함):

  ```bash
  git config user.name dean && git config user.email pqzmggg@gmail.com
  ```

  작성자가 Claude면 GitHub의 squash 머지가 `Co-authored-by: Claude`를 붙인다.
- 커밋 메시지에 `Co-Authored-By`, `Claude-Session` 같은 줄을 넣지 않는다.
- PR 본문·코멘트에 "Generated with Claude Code" 문구나 세션 링크를 넣지 않는다.

## 저장소 구조

- `main`: README와 이 파일만 둔다.
- `gh-pages`: Pages로 공개하는 APT 저장소. 앱마다 폴더 하나(`keymahub-companion/` 등)를 쓴다.
- `gh-pages`는 각 앱 저장소의 릴리스 workflow만 갱신한다. 손으로 고치거나 push하지 않는다. workflow는 자기 폴더만 바꾸고 `--force-with-lease`로 올린다. 설계는 dean-laboratory/keymahub-companion의 `docs/APT.md`.
- 앱을 추가하거나 상태가 바뀌면 README의 표를 같이 고친다.
