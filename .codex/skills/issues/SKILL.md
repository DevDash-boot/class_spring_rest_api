---
name: github-issue
description: gh CLI로 GitHub 이슈(issue)를 생성하고 관리한다. herdr 등 터미널 pane에서 작업하는 에이전트가 사용한다. 사용자가 "이슈 만들어줘", "이슈 등록", "버그 리포트 올려줘", "할 일 이슈로 정리해줘", "이슈 확인해줘"처럼 말하면 스킬 이름을 언급하지 않아도 반드시 사용한다.
---

# GitHub Issue

## 시작 전 점검

```bash
gh auth status                      # 로그인 여부 (실패 시 멈추고 gh auth login 필요하다고 안내)
git remote -v                       # 어느 저장소인지 확인
gh label list                       # 사용 가능한 라벨 확인
```

- herdr에서 여러 pane이 열려 있을 수 있으니 현재 pane의 작업 디렉터리 기준으로 실행하고, 대상 저장소를 사용자에게 한 줄로 확인시킨다.
## 생성 절차

1. **중복 확인**
   ```bash
   gh issue list --state open --search "<핵심 키워드>" --limit 10
   ```
   비슷한 이슈가 있으면 새로 만들지 않고 번호와 URL을 알려준 뒤 사용자에게 묻는다.
2. **본문 작성** (임시 파일 사용: 백틱·따옴표 등 셸 특수문자 문제 방지)
   ```bash
   cat > /tmp/issue-body.md <<'EOT'
   ## 배경
   왜 필요한 작업인지 1~2문장.
 
   ## 작업 내용
   - [ ] 할 일 1
   - [ ] 할 일 2
 
   ## 완료 조건
   - 무엇이 되면 끝인지
 
   ## 참고
   - 관련 링크, 로그, 스크린샷 (없으면 섹션 삭제)
   EOT
   ```
   저장소에 이슈 템플릿(`.github/ISSUE_TEMPLATE/`)이 있으면 그 구조를 따른다. 버그면 재현 방법·기대 결과·실제 결과를 반드시 넣는다.
3. **사용자 확인**: 제목과 본문을 보여주고 승인받은 뒤 생성한다.
4. **생성**
   ```bash
   gh issue create \
     --title "<type>: <한 줄 요약>" \
     --body-file /tmp/issue-body.md \
     --label "<label>"
   ```

## 규칙

- 제목은 50자 이내로 짧게, 타입 접두사(`feat`, `fix`, `docs`, `refactor`, `chore` 등)를 붙인다.
- 존재하지 않는 라벨·담당자·마일스톤은 지정하지 않는다. 사용자가 지정한 것만 `--label`, `--assignee`, `--milestone`으로 추가한다.
- 한 이슈에는 하나의 목적만 담는다. 성격이 다른 작업이 섞여 있으면 나눠서 만들자고 제안한다.
- 생성 후 이슈 번호(`#N`)와 URL을 사용자에게 알려준다. 이후 브랜치·커밋·PR에서 이 번호를 사용한다.
## 보조 명령

```bash
gh issue view <N>                       # 내용 확인
gh issue list --assignee @me            # 내 이슈
gh issue comment <N> --body-file f.md   # 진행 상황 코멘트
gh issue edit <N> --body-file f.md      # 본문 수정
```

## 에러 대응

| 상황 | 대응 |
|---|---|
| 인증 실패 | 멈추고 `gh auth login` 안내 (토큰을 대신 입력받지 않는다) |
| 권한 없음(403) | 저장소·권한을 설명하고 사용자에게 묻는다 |
| 라벨 없음 | 해당 옵션을 빼고 생성 후 알린다 |
 