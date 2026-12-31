# zipmon-docs

집몬 팀(PM · 디자이너 · FE · BE)이 같이 보는 문서를 한곳에 모은 workspace예요.
여기서 Claude Code를 켜면 문서, 화면 코드, 서버 코드를 한꺼번에 볼 수 있어요.

> 📝 지금 구조와 규칙은 회의 전에 잡아 본 **초안**이에요. 팀 회의에서 같이 정하면서 바꿔 가요. 정할 것은 [todo.md](todo.md)에 모아 두었어요.

> ⚠️ 이 레포는 **전체 공개**예요. 비밀번호, API 키, 개인정보, 외부에 알리면 안 되는 내용은 적지 않아요.

## 처음 한 번만

**PM과 디자이너는 [초기설정.md](초기설정.md)를 보고 따라 하면 돼요.** GitHub 로그인부터 평소 사용법까지 차례대로 적어 두었어요. 아래는 개발자용이에요.

세 레포를 **같은 폴더 안에 나란히** 받아요.

```bash
git clone https://github.com/Central-MakeUs/zipmon-docs.git
git clone https://github.com/Central-MakeUs/zipmon-client.git
git clone https://github.com/Central-MakeUs/zipmon-server.git
cd zipmon-docs
git switch -c feature/닉네임 --no-track origin/develop
git push -u origin feature/닉네임
claude
```

작업은 자기 닉네임 브랜치에서 하고, 공통으로 보낼 때 `develop`에 합쳐요. PR은 FE 코드(`zipmon-client`)에만 올려요. 자세한 내용은 [브랜치와 PR 규칙](conventions/pr.md)에 있어요.

`zipmon-client`, `zipmon-server`는 옆 폴더로 가는 바로가기(심볼릭 링크)예요. 코드는 원래 레포에 있고, 커밋도 원래 레포에서 해요.
윈도우에서는 바로가기가 텍스트 파일로 보일 수 있어요. Claude Code는 옆 폴더를 직접 읽도록 설정해 두었으니 그대로 써도 돼요.

문서만 고칠 때는 GitHub 웹에서 자기 브랜치를 고르고 파일을 열어 연필 버튼을 눌러도 돼요.

## 어디에 무엇을 쓰나요

**두 직군 이상이 같이 보면 여기, 한 직군만 보면 그 코드 레포**에 둬요. 예를 들어 FE 아키텍처는 `zipmon-client`에, DB 구조와 쿼리는 `zipmon-server`에 둬요.
같은 내용을 양쪽에 복사하지 않고 링크해요. 읽기는 모두 할 수 있어요.

| 문서 | 내용 | 쓰는 사람 |
|---|---|---|
| [prd.md](prd.md) | 무엇을, 왜 만드는지 | PM만 |
| [requirements.md](requirements.md) | 요구사항 번호별 동작과 확인 기준 | PM만 |
| [prototype/zipmon-app.html](prototype/zipmon-app.html) | 눌러 볼 수 있는 화면 시안 (내려받아 브라우저로 열기). 2차 기능도 들어 있고, 깨어나는 규칙은 requirements.md가 기준 | PM |
| [designsystem.md](designsystem.md) | 색, 글꼴, 3D 에셋 규칙 | 디자이너 |
| [conventions/](conventions/) | [커밋](conventions/commit.md) · [브랜치와 PR](conventions/pr.md) · [공통 코드와 API](conventions/code.md) 규칙 | 개발자 |
| [docs/issues/](docs/issues/) | 같이 정할 일과 제안, 나중에 다시 볼 문제와 해결 기록 (할 일과 버그는 GitHub 이슈) | 모두 |
| [docs/worklog/](docs/worklog/) | 오늘 어디까지 했는지 | 모두 |
| [todo.md](todo.md) | 앞으로 할 일 | 모두 |

`docs/issues/`, `docs/worklog/`는 폴더 안의 `_template.md`를 복사해서 써요.

## 이렇게 물어봐요

- PM: "기획서 대비 지금 어디까지 됐어?"
- 디자이너: "designsystem.md랑 실제 화면 색이 다른 곳 있어?"
- FE: "이 API 응답이 바뀌면 화면에서 어디를 고쳐야 해?"
- BE: "prd.md 기준으로 아직 없는 API가 뭐야?"
- 모두: "오늘 한 일 worklog에 정리해 줘"

자주 하는 일은 스킬로 만들어 두었어요. 올리기 전에 내용을 보여 주고 확인을 받아요.

| 입력 | 하는 일 |
|---|---|
| `/issue 몬스터를 눌러도 줌인이 안 돼` | 알맞은 레포에 GitHub 이슈를 만들어요 |
| `/docs-update` | 합치기 전에 작업 이유는 코드 레포의 `docs/dev-log/`에, 팀에 공유할 진행 상황과 이슈는 `docs/`에 정리해요 |
| `/commit-msg` | 팀 규칙에 맞는 커밋 메시지를 써요 |
| `/pr` | 커밋하고 푸시해요. FE 코드는 PR을 올리고, 문서와 BE 코드는 PR 없이 합쳐요 |

`/issue`와 `/pr`은 [GitHub CLI](https://cli.github.com)를 설치하고 `gh auth login`을 한 번 해 두어야 해요.

이 방식도 정답은 아니에요. 불편한 점은 `docs/issues/`에 남겨서 같이 고쳐요.
