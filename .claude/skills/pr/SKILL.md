---
name: pr
description: 변경 내용을 커밋하고 푸시한다. FE 코드(zipmon-client)는 GitHub PR을 만들고, 문서와 BE 코드는 PR 없이 합친다. PR을 올리거나 작업을 합쳐 달라고 할 때 사용한다.
---

1. 이 레포, `../zipmon-client`, `../zipmon-server`에서 `git -C <경로> status -sb`로 올릴 변경을 찾는다. 여러 레포면 레포별로 따로 한다. 이 브랜치에 열린 PR이 있으면 새로 만들지 않고 거기에 푸시한다.
2. `conventions/pr.md`를 읽는다. 합칠 대상은 `zipmon-docs`와 `zipmon-client`는 `develop`, `zipmon-server`는 미정이니 묻는다. `git -C <경로> fetch` 뒤 `origin/<대상>`과의 차이와 커밋하지 않은 변경을 모두 읽는다. 이번 일과 무관한 파일은 빼고 알린다. 키나 개인정보가 보이면 멈추고 알린다.
   `zipmon-docs`에서 `feature/andy`가 아닌데 `git diff --name-only origin/develop...HEAD -- prd.md requirements.md`나 `git status --short -- prd.md requirements.md`에 파일이 나오면 멈춘다. 두 문서는 PM만 고친다고 알리고, 그 변경을 빼기 전에는 합치지 않는다.
   `zipmon-client`는 **PR**, `zipmon-docs`와 `zipmon-server`는 **PR 없이 합치기**로 한다. 사용자가 방법을 말했으면 그대로 따른다.
   코드 레포면 `/docs-update`를 했는지 확인한다.
   - 개발 기록: `git -C <경로> diff --name-only origin/<대상>...HEAD -- docs/dev-log`와 `git -C <경로> status --short -uall -- docs/dev-log`에 이번 작업의 파일이 있는지 본다.
   - 작업 로그: 이 레포의 `docs/worklog/`에 이번 작업을 적은 자기 파일이 있는지 본다.
   - 기록한 뒤에 코드가 더 바뀌어 내용이 맞지 않는지도 본다.

   빠졌거나 맞지 않으면 무엇이 문제인지 알리고 `/docs-update`를 먼저 할지 묻는다. 사용자가 건너뛰자고 하면 그대로 진행한다. 오타나 설정 한 줄 같은 작은 수정이면 묻지 않는다. 결과는 7번에서 "문서 기록: 있음 / 없음 / 필요 없음"으로 보여 준다.
3. `zipmon-docs`는 자기 `feature/닉네임` 브랜치에서 올린다. `main`이나 `develop`에 있으면 닉네임을 묻고 그 브랜치로 옮긴다. 코드 레포는 `main`이나 `develop`에 있으면 `conventions/pr.md`에 따라 작업별 새 브랜치를 만든다.
4. 커밋 메시지는 `conventions/commit.md`를 따른다. 파일은 이름을 지정해 추가하고 `git add .`은 쓰지 않는다.
5. 레포에 테스트, 린트, 빌드 명령이 있으면 실행한다. 실패하면 멈추고 알린다.
6. PR이면 `conventions/pr.md`의 형식으로 PR 제목과 본문을 쓴다. 확인하지 않은 것을 확인했다고 쓰지 않는다. 해결한 이슈가 없으면 `Closes` 줄을 뺀다. 화면이 바뀌었으면 스크린샷을 붙이라고 알린다.
7. 합치는 방법(PR / PR 없이 합치기)와 대상, 브랜치, 커밋에 담을 파일, 커밋 메시지, PR이면 제목과 본문을 보여 주고 확인을 받는다.
8. 확인을 받으면 커밋하고, PR 없이 합치면 `origin/<대상>`을 브랜치에 merge한다. 충돌이 나면 멈추고 어떤 내용이 겹쳤는지 알린다. `git push -u origin <브랜치>` 한다.
   - PR: 본문을 임시 파일에 쓰고 해당 레포 폴더에서 `gh pr create --base <대상> --title ... --body-file <파일>`로 만든다. 링크를 알려 준다.
   - PR 없이 합치기: merge로 새 내용이 들어왔으면 5번을 다시 한다. `git push origin HEAD:<대상>`으로 합친다. 거절되면 fetch와 merge부터 다시 하고, 강제로 푸시하지 않는다. 합친 커밋을 알려 준다.

`main`에 직접 푸시하거나, 강제 푸시하거나, PR을 병합하지 않는다. `zipmon-client`의 `develop`에는 직접 푸시하지 않는다. 다른 레포의 `develop`에는 확인을 받은 "PR 없이 합치기"로만 푸시한다.
`gh`가 없거나 로그인되지 않았으면 설치와 `gh auth login`을 안내한다.
