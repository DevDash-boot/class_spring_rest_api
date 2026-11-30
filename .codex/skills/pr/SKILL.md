---
name: github-pr
description: gh CLI로 GitHub 풀 리퀘스트(PR)를 생성하고 관리한다. herdr 등 터미널 pane에서 작업하는 에이전트가 사용한다. 사용자가 "PR 올려줘", "PR 만들어줘", "풀리퀘 작성", "PR 본문 정리해줘", "draft PR", "PR 상태 확인"처럼 말하면 스킬 이름을 언급하지 않아도 반드시 사용한다.
---

# GitHub Pull Request

## 시작 전 점검

```bash
gh auth status
git branch --show-current                                         # 기본 브랜치면 멈추고 브랜치부터 만들자고 안내
git status --short                                                # 커밋되지 않은 변경 확인
gh repo view --json defaultBranchRef -q .defaultBranchRef.name    # 기본 브랜치
gh pr list --head "$(git branch --show-current)"                  # 이미 PR이 있는지
```

- 같은 브랜치의 PR이 이미 있으면 새로 만들지 않고 번호·URL을 알려준다. 푸시만 하면 PR에 자동 반영된다.
- 커밋되지 않은 변경이 있으면 PR 생성 전에 사용자에게 알린다.
## 생성 절차

1. **푸시 확인**
   ```bash
   git push -u origin HEAD
   ```
   푸시 전에 사용자 확인을 받는다. 거부되면 강제 푸시하지 말고 상황을 설명하고 묻는다.
2. **변경 범위 파악** (PR 본문의 근거)
   ```bash
   git log origin/<기본브랜치>..HEAD --oneline
   git diff origin/<기본브랜치>...HEAD --stat
   ```

3. **본문 작성**: 저장소에 `.github/pull_request_template.md`가 있으면 그 구조를 따르고, 없으면 아래를 사용한다.
   ```bash
   cat > /tmp/pr-body.md <<'EOT'
   ## 변경 사항
   - 핵심 변경 1
   - 핵심 변경 2
 
   ## 변경 이유
   이슈 배경과 이 접근을 택한 이유.
 
   ## 테스트
   - [ ] 자동 테스트 (실행한 명령 기재)
   - [ ] 수동 확인 (확인한 시나리오 기재)
 
   ## 리뷰 포인트
   특히 봐줬으면 하는 부분, 알려진 한계, 후속 작업.
 
   Closes #<이슈번호>
   EOT
   ```

4. **사용자 확인**: 제목과 본문을 보여주고 승인받은 뒤 생성한다.
5. **생성**
   ```bash
   gh pr create \
     --base <기본브랜치> \
     --head "$(git branch --show-current)" \
     --title "<type>(<scope>): <요약>" \
     --body-file /tmp/pr-body.md
   ```

6. **결과 보고**: PR 번호와 URL, draft 여부, 연결된 이슈를 알려준다.
## 규칙

- 제목은 커밋과 같은 Conventional Commits 형식, 70자 이내.
- 이슈를 닫으려면 본문에 `Closes #N`(또는 `Fixes #N`)을 쓴다. 이슈 번호를 모르면 임의로 만들지 말고 묻는다.
- 아직 작업 중이거나 CI가 불안정하면 `--draft`를 붙인다.
- **테스트 섹션에는 실제로 실행한 것만 체크한다.** 실행하지 않은 항목은 체크하지 않고 이유를 적는다.
- 리뷰어·라벨·담당자는 사용자가 지정했을 때만 `--reviewer`, `--label`, `--assignee`로 추가한다. 존재하지 않는 라벨은 쓰지 않는다 (`gh label list`로 확인).
- PR 하나에는 하나의 목적만 담는다. 변경이 너무 크면 나누자고 제안한다.
- 머지(`gh pr merge`), 닫기(`gh pr close`), 브랜치 삭제는 사용자가 명시적으로 요청했을 때만 한다.
## 보조 명령

```bash
gh pr status                    # 내 PR 현황
gh pr checks                    # CI 상태
gh pr view <N>                  # 내용 확인
gh pr edit <N> --body-file f.md # 본문 수정
gh pr ready <N>                 # draft 해제
gh pr comment <N> --body-file f.md
```

## 에러 대응

| 상황 | 대응 |
|---|---|
| 인증 실패 | 멈추고 `gh auth login` 안내 |
| 권한 없음 / fork 저장소 | 권한을 설명하고 fork 기반 PR(`--repo`, `--head user:branch`)이 필요한지 묻는다 |
| 머지 충돌 | 임의로 해결하지 않는다. 충돌 파일과 양쪽 의도를 설명하고 방향을 묻는다 |
| 변경 없음(base와 동일) | PR을 만들 수 없음을 알리고 커밋 여부를 확인한다 |
 