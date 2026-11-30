설명

git으로 작업용 브랜치(branch)를 규칙에 맞게 생성하고 전환한다. herdr 등 터미널 pane에서 작업하는 에이전트가 사용한다. 사용자가 "브랜치 따줘", "브랜치 만들어줘", "새 브랜치에서 작업하자", "이슈 12번 작업 시작", "브랜치 이름 정해줘"처럼 말하면 스킬 이름을 언급하지 않아도 반드시 사용한다.

GitHub Branch
시작 전 점검
bash
git rev-parse --show-toplevel
git status --short                  # 커밋되지 않은 변경 확인
git branch --show-current           # 현재 브랜치
gh repo view --json defaultBranchRef -q .defaultBranchRef.name   # 기본 브랜치 (main/master/develop 하드코딩 금지)
브랜치 이름 규칙
<type>/<이슈번호>-<짧은-영문-슬러그>
예) feat/12-add-payment-webhook
fix/21-order-status-null
타입: feat, fix, refactor, docs, test, chore, style, perf, ci
슬러그는 소문자 영문·숫자·하이픈만 사용한다 (한글·공백·대문자 금지). 한글 이슈 제목이면 핵심만 영어로 옮긴다.
이슈 번호가 없으면 <type>/<slug>로 만든다.
저장소에 기존 브랜치 규칙이 있으면(git branch -a로 확인) 그 규칙을 우선한다.
생성 절차
최신 기준점 가져오기
bash
git fetch origin
같은 이름의 브랜치가 이미 있는지 확인
bash
git branch --list "<branch>"
git ls-remote --heads origin "<branch>"

있으면 새로 만들지 않고 사용자에게 전환할지 묻는다. 3. 기본 브랜치 최신 상태에서 분기

bash
git switch -c <branch> origin/<기본브랜치>
결과 보고: 생성한 브랜치 이름과 분기 기준을 알려준다.
규칙
기본 브랜치(main/master/develop)에서 직접 작업하지 않는다. 지금 기본 브랜치 위에 있다면 반드시 브랜치부터 만든다.
이미 작업 브랜치 위에 있고 사용자가 이어서 작업하길 원하면 새로 만들지 않는다.
커밋되지 않은 변경이 있으면 전환 전에 사용자에게 알린다. 변경을 새 브랜치로 가져가려면 git switch -c <branch>(기준점 지정 없이)를 쓴다. git stash는 사용자가 요청할 때만 사용한다.
브랜치 삭제(git branch -D, git push --delete)와 강제 이동은 사용자가 명시적으로 요청했을 때만 한다.
브랜치 생성만 하고 푸시는 하지 않는다. 푸시는 커밋 이후 별도 단계에서 한다.
보조 명령
bash
git branch -vv                  # 로컬 브랜치와 추적 상태
git switch <branch>             # 기존 브랜치로 전환
git branch -m <new-name>        # 아직 푸시하지 않은 브랜치 이름 변경