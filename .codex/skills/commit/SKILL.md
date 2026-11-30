설명

git 변경사항을 검토하고 Conventional Commits 형식으로 커밋(commit)하며 필요 시 푸시한다. herdr 등 터미널 pane에서 작업하는 에이전트가 사용한다. 사용자가 "커밋해줘", "커밋 메시지 써줘", "변경사항 저장해줘", "푸시해줘", "작업한 거 올려줘"처럼 말하면 스킬 이름을 언급하지 않아도 반드시 사용한다.

GitHub Commit
시작 전 점검
bash
git branch --show-current       # 기본 브랜치(main/master/develop)면 멈추고 브랜치부터 만들자고 안내
git status --short
git log --oneline -10           # 기존 커밋 메시지 언어·스타일 확인
커밋 절차
변경 범위 파악
bash
git diff                      # 스테이징 전 변경
git diff --staged             # 이미 스테이징된 변경

성격이 다른 변경이 섞여 있으면 논리 단위별로 나눠서 여러 번 커밋한다 (git add -p 또는 파일 단위).

관련 파일만 스테이징
bash
git add <파일 경로들>

git add -A / git add .를 습관적으로 쓰지 않는다. 이번 작업과 무관한 변경은 제외하고 사용자에게 알린다.

스테이징 검토
bash
git diff --staged

아래가 보이면 커밋하지 말고 멈춘다.

비밀값: .env, API 키, 토큰, 비밀번호, 인증서, 개인정보
디버그 코드(console.log, print, TODO: remove), 빌드 산출물, 대용량 바이너리
메시지 작성 후 커밋 (파일로 전달해 특수문자 문제 방지)
bash
cat > /tmp/commit-msg.txt <<'EOT'
<type>(<scope>): <요약>

<본문: 무엇을, 왜 바꿨는지>

Refs #<이슈번호>
EOT
git commit -F /tmp/commit-msg.txt
메시지 형식 (Conventional Commits)
<type>(<scope>): <요약, 50자 이내, 마침표 없음>

<본문: 72자 내외로 줄바꿈. "어떻게"보다 "왜"를 쓴다>

Refs #<이슈번호>
타입: feat, fix, refactor, docs, test, chore, style, perf, ci, build
scope는 모듈·기능 이름 (예: payment, order). 모호하면 생략한다.
요약은 저장소의 기존 커밋 언어(한국어/영어)를 따른다.
이슈를 닫는 것은 PR 본문의 Closes #N으로 한다. 커밋에는 Refs #N을 쓴다.
요약만으로 충분한 작은 변경은 본문을 생략해도 된다.
푸시

사용자가 요청했거나 PR 생성이 이어질 때만 푸시한다. 푸시 전에 커밋 목록을 보여주고 확인받는다.

bash
git push -u origin HEAD
금지 사항
기본 브랜치에 직접 커밋·푸시하지 않는다.
--no-verify로 훅을 우회하지 않는다. pre-commit이 실패하면 원인을 고치고 새로 커밋한다.
이미 푸시한 커밋은 --amend/rebase로 수정하지 않는다 (사용자가 요청한 경우 제외).
git push --force, git reset --hard는 사용자가 명시적으로 요청했을 때만 쓰고, 강제 푸시가 필요하면 --force-with-lease를 쓴다.
푸시가 거부되면(non-fast-forward 등) 강제로 밀지 말고 git fetch 후 상황을 설명하고 묻는다.
보고 형식
커밋 해시(짧게)와 메시지 한 줄 목록
스테이징하지 않고 남겨둔 파일과 그 이유
푸시 여부