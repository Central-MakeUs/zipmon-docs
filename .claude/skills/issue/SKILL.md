---
name: issue
description: 말로 설명한 할 일이나 버그를 정리해 알맞은 레포에 GitHub 이슈로 만든다. 이슈를 만들어 달라고 할 때 사용한다.
---

1. 레포를 고른다. 화면은 `Central-MakeUs/zipmon-client`, 서버는 `Central-MakeUs/zipmon-server`, 기획·디자인·문서는 `Central-MakeUs/zipmon-docs`. FE와 BE 일이 모두 있으면 레포별로 나눈다. 어디인지 모르겠으면 묻는다.
2. `gh issue list -R <레포> --state all --search "<핵심어>"`로 같은 이슈가 있는지 본다. 있으면 새로 만들지 말고 알린다.
3. 관련된 `prd.md`, `designsystem.md`, 코드를 읽고 아래 형식으로 쓴다. 모르는 내용은 지어내지 말고 "미정"으로 둔다.

   ```
   ## 배경
   ## 할 일
   - [ ]
   ## 완료 기준
   ```

   버그면 "할 일" 대신 "재현 방법 / 기대한 결과 / 실제 결과"를 쓴다.
4. 제목 앞에 기능은 `[FEAT]`, 버그는 `[BUG]`를 붙인다. 예: `[BUG] 몬스터를 눌러도 줌인이 안 됨`. 라벨은 버그 `bug`, 기능 `enhancement`, 문서 `documentation` 중 하나를 붙인다. 담당자는 사용자가 말했을 때만 지정한다.
5. 레포, 제목, 본문, 라벨을 보여 주고 확인을 받는다. 전체 공개 레포이므로 키, 개인정보가 없는지도 본다.
6. 확인을 받으면 본문을 임시 파일에 쓰고 `gh issue create -R <레포> --title ... --body-file <파일> --label ...`로 만든 뒤 링크를 알려 준다. 나눠 만든 이슈는 서로 링크한다.

`gh`가 없거나 로그인되지 않았으면 설치와 `gh auth login`을 안내하고, 작성한 내용은 GitHub 웹에 붙여 넣을 수 있게 보여 준다.
