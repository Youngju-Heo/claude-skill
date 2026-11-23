---
name: plan2027-workflow
description: GitHub Issue 번호를 받아 2027년 사업계획 작업(메일 대응, 자료수집, 미팅 정리, 초안 작성, 검토 반영, pptx 출력)을 처리하고, 산출물을 plan2027 저장소에 기록한 뒤 Issue를 갱신할 때 사용한다.
argument-hint: "[issue-number]"
disable-model-invocation: true
---

# 2027 사업계획 워크플로 (plan2027)

GitHub Issue를 작업 단위로 처리한다. Issue의 머리말에 따라 일을 하고, 기록·산출물을
`plan2027` 저장소 폴더에 쌓은 뒤 Issue를 갱신한다. 산출 문서는 둘이다:
경영진 공유용 부서 사업계획(`exec-plan/`)과 이를 실행 단위로 푼 부서 내부 업무계획
(`team-plan/`). 중간 자료는 모두 md로 정리·보관하고 최종본만 pptx로 만든다.

대상: 저장소 `Youngju-Heo/plan2027`, 도구는 `gh` CLI.
아직 구상 단계이므로 규칙을 이 문서 밖으로 확장하지 마라.

## 0. 사전 확인

- `gh auth status`가 실패하면 `gh auth login`을 안내하고 중단하라. 새 토큰을
  요구하지 마라.
- `plan2027` 로컬 클론 위치: 환경변수 `PLAN2027_ROOT`, 없으면 `C:\work\plan2027`.
  이 경로가 git 클론이 아니면 위치를 묻고, 사용자가 클론이 없다고 하면 클론할지 물어라.
  git 명령은 `git -C <root>`로 실행하라.
- origin이 `Youngju-Heo/plan2027`인지 일치 여부만 출력하는 명령으로 확인하라.
  PowerShell: `(git -C <root> remote get-url origin) -match 'github\.com[:/]Youngju-Heo/plan2027(\.git)?/?$'` (True/False)
  Git Bash: `git -C <root> remote get-url origin | grep -qiE 'github\.com[:/]Youngju-Heo/plan2027(\.git)?/?$' && echo match || echo mismatch`
  원본 URL(토큰이 들어 있을 수 있다)을 출력하지 마라. 명령이 실패해도 원본 명령을 다시
  실행하지 마라. 불일치하면 위치·저장소를 묻고 중단하라. 이후 모든
  `gh` 명령은 `-R Youngju-Heo/plan2027`을 붙인다.
- 작업 전 `git status`로 미커밋 변경을 확인하라. 있으면 사용자에게 알리고 처리
  방법을 물어라. 깨끗하면 `git -C <root> ls-remote --heads origin`이 비어 있지 않을
  때만 `git pull`로 최신화하라(원격이 비어 있으면 건너뛴다).

## 1. Issue 확인

`$ARGUMENTS`의 Issue 번호를 받는다.

- 조회: `gh issue view {n} -R Youngju-Heo/plan2027 --json number,title,body,state,labels,comments`
- `closed`면 재개할지 묻고, 재개하면 `gh issue reopen {n} -R Youngju-Heo/plan2027` 후 계속, 아니면 중단하라.
- **번호가 없으면** 사용자 지시로 머리말 붙은 제목·본문을 제안하라. 확인 후
  `gh issue create -R Youngju-Heo/plan2027 --title ... --body-file <파일>`로 만들고, 생성된 번호로 계속한다.
  확인 없이 만들지 마라.
- 이력 파악: Issue 댓글과 대상 폴더의 기존 내용을 읽어라.

## 2. 준비

다음을 **한 번에** 확인받아라. 이미 갖춰진 항목(재호출된 `[메일]` 등)은 건너뛴다.

- **대상 폴더**: 머리말별 위치는 §3 표를 따른다. `[메일]`은 상대방 폴더, `[미팅]`은
  미팅 폴더명(`yymmdd-{대상}-{제목}`)을 추천해 확인 후 만들고, 사용자가 자료를 넣은 뒤
  진행하라. `mail/` 루트에 메일 클라이언트가 저장한 eml이 있으면 상대방 폴더로 옮기고
  `yymmdd-hhmm-in-{제목}.eml`로 개명하는 것도 이 확인에 포함한다.
- **머리말**: Issue 제목 앞 머리말(`[메일]` `[자료수집]` `[미팅]` `[초안]`
  `[검토반영]` `[출력]`)이 없으면 제목·본문으로 종류를 추정해 추천하라. 확인 후
  `gh issue edit {n} -R Youngju-Heo/plan2027 --title "..."`로 붙인다.
- **진행 중 전환**: 먼저 `gh label list -R Youngju-Heo/plan2027 --search doing`으로
  `doing` 라벨이 있는지 확인하라(부분 일치 검색이므로 이름이 정확히 `doing`인 라벨로 판단한다). 없으면 라벨 생성을 이 확인에 포함하고, 확인 후
  `gh label create doing -R Youngju-Heo/plan2027 --color FBCA04 --description "진행 중"`을
  먼저 실행한다. 그다음 `gh issue edit {n} -R Youngju-Heo/plan2027 --add-label doing`.

## 3. 머리말별 처리

| 머리말 | 입력 | 처리 | 산출물 위치 |
|---|---|---|---|
| `[메일]` | `*.eml` (위치를 묻고 받는다. `mail/` 루트에 놓인 것 포함). 우리 쪽 발송본도 받으면 `out`으로 보관 | 상대방 폴더가 있으면 누적(재호출 시 이전 결과 댓글의 경로 또는 폴더명의 `{발신자}`로 찾는다), 없으면 첫 메일 기준으로 생성. 원본·첨부 저장, `summary.md`에 메일별 섹션 추가. 회신 초안은 사용자가 요청할 때만 | `mail/yymmdd-{발신자}-{제목}/` (`{발신자}`는 사내 전달자가 아니라 실제 외부 상대방) |
| `[자료수집]` | Issue 본문·사용자 지시·받은 파일 | 실적·방침·시장 자료 등 수집, 원본 보관과 md 정리 | `reference/` |
| `[미팅]` | 사용자가 미팅 폴더에 넣은 메모·자료 | 사용자 요청 방식대로 정리·요약(`summary.md`) | `meeting/yymmdd-{대상}-{제목}/` |
| `[초안]` | `reference/` `mail/` `meeting/` 자료 | 대상 문서(exec/team)의 md 작성·보강 | `exec-plan/` 또는 `team-plan/` |
| `[검토반영]` | 피드백(메일·미팅·지시) | md에 반영하고 반영 내역을 결과 댓글에 기록 | 위와 같음 |
| `[출력]` | 대상 문서 md + 양식 pptx | `pptx` 스킬로 생성 | `output/yymmdd-{exec-plan\|team-plan}.pptx` |

메일 폴더 구조:

```
mail/yymmdd-{발신자}-{제목}/              # 상대방 단위
├─ yymmdd-hhmm-{in|out}-{제목}.eml        # 메일마다 누적
├─ attachments/
├─ summary.md                            # 메일별 섹션을 시간순으로 누적
└─ reply-draft.md                        # 요청 시에만
```

메일·미팅 폴더명의 대상·제목 부분은 한글을 허용한다. eml 파일명·폴더명에서는
Windows 금지 문자(`\ / : * ? " < > |`)를 제거한다(예: "FW:" → "FW").

추가 규칙:

- 메일 첨부는 `attachments/`에만 둔다. `reference/`로 복사하지 마라.
- `exec-plan/`·`team-plan/`이 비어 있으면 첫 `[초안]`에서 파일 구성을 제안해 확인받고,
  이후에는 기존 구성을 따른다.
- `team-plan` 대상 `[초안]`·`[검토반영]`: `exec-plan` 과제 중 `team-plan`에 대응
  항목이 없는 것을 보고만 하라(자동 수정 없음).
- `[출력]`: 대상 문서와 양식 pptx 경로(`mail/*/attachments/` 등)를 매번 물어라.
  `pptx` 스킬로 양식에 내용을 채워 생성하고, 같은 이름이 있으면 덮어쓰지 말고 `-02`부터
  순번을 붙인다. `pptx` 스킬이 없으면 중단하고 알려라.

## 4. 기록

1. 추가·변경 파일 목록과 크기를 보여주고 확인받아라.
2. 바이너리 파일이 있는데 저장소 `.gitattributes`에 LFS 추적 규칙이 없으면 함께
   경고하라.
3. 확인 후 main에 직접 커밋하고 push하라. 메시지는 `docs: #{n} 제목`이며 제목은
   머리말을 뺀 작업 요약이다(예: `docs: #3 경영진 계획 2장 초안`).
   Co-Authored-By는 넣지 마라.
   스테이징은 이번 작업이 만들거나 바꾼 파일을 경로로 지정하라(`git add <경로>`).
   `git add -A`와 `git commit -a`는 쓰지 마라.
   첫 커밋 전에 `git -C <root> branch --show-current`가 `main`이 아니면
   `git -C <root> branch -M main`을 실행한다(빈 원격 clone은 `master`일 수 있다).
   원격이 비어 있던 첫 push는 `git push -u origin main`으로 한다.
4. **push할 때마다** Issue에 결과 댓글을 1건 남겨라(markdown). 이번 push의 커밋 메시지,
   작업 내용 간략 요약, 추가·변경 파일 경로를 담는다.
   `gh issue comment {n} -R Youngju-Heo/plan2027 --body-file <파일>`

한글 인코딩 문제를 피하려고 Issue 본문·댓글은 임시 UTF-8 파일을 **클론 밖**(시스템 임시
폴더)에 써서 `--body-file`로 넘기고, 쓴 뒤에는 지워라.

## 5. 완료

- 사용자 확인 후에만 닫아라. 확인 없이 닫지 마라.
- `[메일]`은 매 처리 끝에 대응 종료 여부를 한 번 묻고, **종료할 때만** 닫아라. 그 외에는
  `doing`을 유지한다.
- 닫기 직전에 Issue 본문이 비어 있거나 제목을 반복한 수준이면 부실로 본다. 최초 결과
  댓글과 산출물을 바탕으로 목적·범위·주요 결과를 요약한 초안을 보여주고 확인받은 뒤,
  기존 본문 뒤에 덧붙여라(`gh issue edit {n} -R Youngju-Heo/plan2027 --body-file <파일>`).
  `--body-file`은 본문 전체를 교체하므로 임시 파일에 재조회한 기존 본문 + 구분선(`---`) +
  요약을 모두 담아라.
  충분하면 건너뛴다.
- 순서: `gh issue edit {n} -R Youngju-Heo/plan2027 --remove-label doing` →
  `gh issue close {n} -R Youngju-Heo/plan2027` → Issue를 다시 조회해 `state: CLOSED`
  확인.

## 제약

- 수정 가능한 것은 대상 Issue의 제목·본문·댓글·`doing` 라벨·open/closed뿐이다.
  확인 후 Issue 생성과 `doing` 라벨 생성만 추가로 허용한다.
- Issue를 삭제하거나 다른 Issue를 수정하지 마라.
- 메일을 직접 발송하지 마라. 회신 초안 작성까지만 한다.
- 사용자 확인 없이 Issue 상태·제목이나 폴더 구조를 바꾸지 마라.
- origin URL·토큰을 출력하거나 기록하지 마라.
