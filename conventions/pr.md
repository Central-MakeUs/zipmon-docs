# 브랜치 · PR 규칙

> **초안** · 다 같이 확인하고 확정해요.
> 브랜치 방식은 레포에 따라 달라요. PR 쓰기와 리뷰하기는 세 레포에 똑같이 적용해요.

PR(Pull Request)은 "내가 바꾼 내용을 합쳐도 될지 봐 주세요"라는 요청이에요.
작업은 브랜치(복사본)에서 하고 `develop`에 합쳐요.

## PR은 언제 올리나요

**GitHub 이슈를 해결한 작업만 PR을 올려요.** 나머지는 PR 없이 바로 `develop`에 합쳐요.

| 작업 | 합치는 방법 |
|---|---|
| 이슈를 해결함 | PR을 올리고 리뷰를 받아 합쳐요 |
| 그 밖의 작업 | PR 없이 `develop`에 합쳐요 |

PR 없이 합치는 방법이에요. `/pr`을 쓰면 확인을 받고 대신 해 줘요.

```bash
git fetch
git merge origin/develop
git push origin HEAD
git push origin HEAD:develop
```

- 코드 레포는 합치기 전에 테스트와 린트를 통과해야 해요.
- 마지막 명령이 거절되면 그사이 다른 사람이 합친 거예요. 처음부터 다시 해요. 강제로 푸시하지 않아요.
- `main`에는 바로 푸시하지 않아요.

## zipmon-docs: 닉네임 브랜치

각자 자기 브랜치에서 작업하고, 공통으로 보낼 때 `develop`에 합쳐요.

| 브랜치 | 역할 |
|---|---|
| `feature/andy` | PM |
| `feature/ssoya` | 디자이너 |
| `feature/bello` | FE |
| `feature/nuleong` | FE |
| `feature/ck` | BE |

닉네임 철자는 아직 본인 확인 전이에요.

처음 한 번, 자기 브랜치를 만들어요.

```bash
git fetch
git switch -c feature/닉네임 --no-track origin/develop
git push -u origin feature/닉네임
```

작업을 시작할 때와 합치기 전에는 다른 사람이 합친 내용을 받아요.

```bash
git fetch
git merge origin/develop
```

이슈를 해결했으면 PR을 `feature/닉네임` → `develop`으로 올리고 **Create a merge commit**으로 합쳐요. 브랜치는 계속 쓰니까 지우지 않아요.
Squash로 합치면 다음 PR에서 이미 합친 내용이 다시 나오거나 충돌할 수 있어요.

`develop`을 언제 `main`에 합칠지는 미정이에요.

## zipmon-client: 작업별 브랜치 (초안)

사람이 아니라 **작업마다** 브랜치를 만들고, 합치면 지워요.

- `main`: 배포하는 코드
- `develop`: 다음 배포를 준비하며 작업을 모으는 곳
- `feature/작업이름`: 기능 하나. 예: `feature/boilerplate`, `feature/12-monster-zoom`
- `fix/작업이름`: 버그 하나. 예: `fix/15-timer-stop`

`zipmon-server`의 방식은 BE가 정해요.

1. 최신 `develop`에서 브랜치를 만들어 작업해요.
2. 작업 이유와 결정을 `docs/dev-log/`에 남겨요. (`/docs-update`) 작은 수정은 없어도 돼요.
3. `develop`에 합쳐요. (`/pr`)
   - 이슈를 해결한 작업: PR을 올려요. 다른 사람 1명 이상이 승인하면 올린 사람이 **Squash and merge**로 합쳐요. 커밋 여러 개가 `develop`에는 하나로 남아요.
   - 그 밖의 작업: PR 없이 합쳐요.
4. 합친 브랜치는 지워요.
5. 배포할 때 `develop`을 `main`에 **Create a merge commit**으로 합쳐요.

이슈가 없으면 브랜치 이름에서 번호를 빼요.

## PR 쓰기

- 제목은 커밋 규칙과 같은 형식이에요. Squash로 합치면 이 제목이 `develop`의 커밋 제목이 돼요. (커밋이 하나뿐이면 그 커밋의 제목이 쓰여요)
- PR 하나에는 한 가지 일만 담아요. 바뀐 코드가 300줄을 넘으면 나눌 수 있는지 봐요.
- 화면이 바뀌면 스크린샷이나 영상을 붙여요.
- 아직 작업 중이면 Draft PR로 올려요.

본문 형식:

```
## 무엇을 바꿨나요
## 왜 바꿨나요
## 확인한 것
## 리뷰할 때 봐 주세요

Closes #이슈번호
```

`Closes`를 쓰면 기본 브랜치(지금은 `main`)에 합쳐질 때 이슈가 자동으로 닫혀요. `develop`에 합칠 때는 닫히지 않으니 직접 닫아요. 다른 레포의 이슈는 `Closes Central-MakeUs/zipmon-docs#12`처럼 쓰고, 일부만 끝났으면 `Refs`를 써요.

## 리뷰하기

- 하루 안에 봐요. 늦어지면 언제 볼지 댓글로 알려요.
- 사람이 아니라 코드에 대해 말하고, 이유를 같이 적어요.
- 꼭 고쳐야 하는지 알 수 있게 댓글 앞에 표시해요.

| 표시 | 뜻 |
|---|---|
| `[필수]` | 고쳐야 합칠 수 있어요. 버그, 보안, 기획과 다른 동작 |
| `[제안]` | 이게 더 좋아 보여요. 판단은 올린 사람이 해요 |
| `[질문]` | 이해가 안 돼서 물어봐요 |
