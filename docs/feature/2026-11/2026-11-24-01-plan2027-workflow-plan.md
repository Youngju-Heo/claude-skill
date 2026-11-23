# plan2027-workflow 스킬 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

## 원 요청

> .claude\skills\preproj-workflow\SKILL.md
> 내용을 기반으로 github 기반 plan2027 프로젝트
> https://github.com/Youngju-Heo/plan2027 로 타겟하며
> 주된 내용은 2027년 사업계획을 작성하는 skill 을 만들고 싶어요. skill 이름은 plan2027-workflow

**Goal:** preproj-workflow를 바탕으로 GitHub Issue 기반 2027 사업계획 작성 스킬 `plan2027-workflow`를 추가하고 README·PROJECT_OVERVIEW에 반영한다.

**Architecture:** 단일 `SKILL.md`(코드 없음). preproj-workflow의 절 구성(0 사전 확인 ~ 5 완료, 제약)을 유지하고 ADO 조작을 `gh` CLI로 바꾼다. 처리 종류는 머리말 6종.

**Tech Stack:** Claude Code 스킬(markdown + frontmatter), `gh` CLI, git, `pptx` 스킬(anthropic-skills).

**Spec:** [2026-11-24-01-plan2027-workflow-design.md](2026-11-24-01-plan2027-workflow-design.md)

## Global Constraints

- 스킬 경로: `.claude/skills/plan2027-workflow/SKILL.md`
- frontmatter: `name: plan2027-workflow`, `argument-hint: "[issue-number]"`, `disable-model-invocation: true`, description은 한국어 한 문장(preproj 형식).
- 대상 저장소 `Youngju-Heo/plan2027` 고정, 로컬 클론 `PLAN2027_ROOT` 없으면 `C:\work\plan2027`.
- 진행 중 라벨 `doing`. 상태: open / open+`doing` / closed.
- 머리말: `[메일]` `[자료수집]` `[미팅]` `[초안]` `[검토반영]` `[출력]`.
- 폴더: `mail/` `reference/` `meeting/` `exec-plan/` `team-plan/` `output/`.
- 커밋: plan2027 main 직접, `docs: #{n} 제목`(머리말 제외), Co-Authored-By 금지, 경로 지정 `git add`(`-A`·`commit -a` 금지).
- 문서·스킬은 한국어. **공개 저장소**: 메일 발신자·주소, 양식 파일명·내용, 사업계획 내용을 넣지 않는다.
- ADO·`ado.ps1`·MCP 서버 의존 금지.

## Review Focus

1. 원격이 빈 저장소(커밋 0)일 때 — `git pull`이 실패하지 않고 건너뛰며, 첫 push는 `git push -u origin main`.
2. 한글이 든 Issue 제목·본문·댓글 — PowerShell 인자 대신 UTF-8 파일 + `--body-file`로 넘겨 깨지지 않을 것(제목은 짧으므로 인자 허용, 깨지면 재조회로 확인).
3. `origin` URL에 자격 증명이 박혀 있을 때 — 스킬이 URL을 출력·댓글·문서에 그대로 옮기지 않을 것(저장소 일치 확인은 `owner/repo` 부분만 비교).
4. `mail/` 루트의 메일 클라이언트 저장 eml — 확인 없이 옮기거나 이름을 바꾸지 않을 것.
5. 같은 날 같은 문서 재출력 — 기존 pptx를 덮어쓰지 않고 `-02` 순번.

각 항목은 Task 1의 해당 절 문구로 고정하고, Task 1 Step 2의 grep 검증에 포함한다.

---

### Task 1: SKILL.md 작성

**Files:**
- Create: `.claude/skills/plan2027-workflow/SKILL.md`
- 참조(수정 금지): `.claude/skills/preproj-workflow/SKILL.md`

**Interfaces:**
- Produces: 스킬 이름·호출법·머리말·폴더 이름(Task 2 문서가 그대로 인용).

- [ ] **Step 1: SKILL.md 작성** — preproj의 절 구성과 문체(명령형, 간결)를 따르고 설계 문서의 결정을 아래 절에 배치한다. 분량은 preproj와 비슷하게(약 120줄 이내).

  - 머리말 문단: Issue → 머리말별 처리 → plan2027 폴더 기록 → Issue 갱신. 두 산출 문서(`exec-plan`, `team-plan`)와 "중간 자료는 md, 최종본만 pptx" 원칙. "규칙을 이 문서 밖으로 확장하지 마라" 유지.
  - **0. 사전 확인**: `gh auth status` 실패 시 `gh auth login` 안내 후 중단. 클론 위치 확인(git 클론이 아니면 위치를 묻고, 없다고 하면 클론 여부를 물음). `git -C <root> remote get-url origin`의 `owner/repo`가 `Youngju-Heo/plan2027`인지 확인(URL 전체를 출력하지 마라). 미커밋 변경 확인 → 있으면 묻기. 깨끗하면 `git -C <root> ls-remote --heads origin`이 비어 있지 않을 때만 `git pull`. 이후 모든 `gh` 명령은 `-R Youngju-Heo/plan2027`.
  - **1. Issue 확인**: `$ARGUMENTS`의 번호. 조회 `gh issue view {n} -R ... --json number,title,body,state,labels,comments`. closed면 재개 여부를 묻고 중단. **번호가 없으면** 사용자 지시로 머리말 붙은 제목·본문을 제안 → 확인 후 `gh issue create --title ... --body-file <파일>` → 생성 번호로 계속. 이력 파악: 댓글과 대상 폴더 기존 내용.
  - **2. 준비**(한 번에 확인, 갖춰진 항목 생략): 대상 폴더(머리말별 위치, `[메일]` 상대방 폴더·`[미팅]` 폴더명 추천), 머리말(없으면 추정·추천 후 `gh issue edit {n} --title`), 진행 중 전환(`doing` 라벨이 저장소에 없으면 `gh label create doing --color FBCA04 --description "진행 중"`을 이 확인에 포함, 부착 `gh issue edit {n} --add-label doing`). `mail/` 루트 eml 이동·개명도 여기서 확인.
  - **3. 머리말별 처리**: 설계 문서의 머리말 표를 그대로 옮긴다. preproj의 메일 폴더 구조 블록과 Windows 금지 문자 규칙을 가져온다. 추가 규칙:
    - 메일 첨부는 `attachments/`에만, `reference/`로 복사하지 않음.
    - `exec-plan/`·`team-plan/`이 비어 있으면 첫 `[초안]`에서 파일 구성 제안·확인, 이후 기존 구성 따름.
    - `team-plan` 대상 `[초안]`·`[검토반영]`: `exec-plan` 과제 중 대응 없는 것을 보고만.
    - `[출력]`: 대상 문서와 양식 pptx 경로를 묻는다(`mail/*/attachments/` 등). `pptx` 스킬로 양식에 내용을 채워 `output/yymmdd-{exec-plan|team-plan}.pptx` 생성, 같은 이름이 있으면 `-02`부터 순번. `pptx` 스킬이 없으면 중단·안내.
  - **4. 기록**: preproj §4의 1~3을 따르되 메시지 `docs: #{n} 제목`(예: `docs: #3 경영진 계획 2장 초안`), `.gitignore` 문단은 제외(plan2027엔 해당 규칙 없음). 원격이 비어 있던 첫 push는 `git push -u origin main`. **push마다** 결과 댓글 1건(markdown): 커밋 메시지, 작업 요약, 추가·변경 파일 경로. `gh issue comment {n} --body-file <파일>`.
  - 본문·댓글 파일 규칙: 임시 UTF-8 파일을 **클론 밖**(시스템 임시 폴더)에 써서 `--body-file`로 넘기고, 쓰고 나면 지운다.
  - **5. 완료**: 확인 후에만. `[메일]`은 대응 종료 시에만. 닫기 전 Issue 본문이 비었거나 제목 반복 수준이면 결과 기반 요약 초안을 확인받아 기존 본문 뒤에 덧붙임(`gh issue edit {n} --body-file`). `gh issue edit {n} --remove-label doing` → `gh issue close {n}` → 재조회로 `state: CLOSED` 확인.
  - **제약**: 설계 문서 "제약" 절 그대로 + "origin URL·토큰을 출력·기록하지 마라".

- [ ] **Step 2: 검증**

  ```bash
  f=.claude/skills/plan2027-workflow/SKILL.md
  head -6 $f                                  # name/description/argument-hint/disable-model-invocation 4개 확인
  for k in '\[메일\]' '\[자료수집\]' '\[미팅\]' '\[초안\]' '\[검토반영\]' '\[출력\]' \
           'PLAN2027_ROOT' 'doing' 'body-file' 'ls-remote' 'push -u origin main' \
           '\-02' 'exec-plan' 'team-plan' 'pptx'; do grep -q "$k" $f || echo "MISSING $k"; done
  grep -nE 'ado\.ps1|Invoke-Ado|dev\.azure|@[a-z0-9.-]+\.(co\.kr|com)' $f   # 출력 없어야 함
  gh issue edit --help | grep -E -- '--add-label|--remove-label|--body-file|--title'   # 4개 옵션 존재
  gh issue comment --help | grep -- '--body-file'
  gh label create --help | grep -E -- '--color|--description'
  ```

  Expected: `MISSING` 없음, 금지어 grep 출력 없음, gh 옵션 모두 존재.

  추가로 plan2027 로컬 클론 `mail/`의 eml 파일명에서 발신자 이름·주소·제목 단어를 런타임에 뽑아 SKILL.md에 grep(출력 없어야 함). **그 단어들을 어떤 파일에도 적지 마라.**

- [ ] **Step 3: 커밋**

  ```bash
  git add .claude/skills/plan2027-workflow/SKILL.md
  git commit -m "feat: plan2027-workflow 스킬 추가"
  ```

### Task 2: README·PROJECT_OVERVIEW 갱신

**Files:**
- Modify: `README.md` (첫머리 구성 목록, 7장 뒤 새 8장, 기존 8·9장 → 9·10장)
- Modify: `PROJECT_OVERVIEW.md` (첫 문단 목록, 구조 트리, 각 파일 역할, 적용 방법)

**Interfaces:**
- Consumes: Task 1의 이름·호출법·머리말·폴더.

- [ ] **Step 1: README.md**
  - 첫머리 "구성은 5가지" 문장을 6가지로 바꾸고 `plan2027-workflow`(2027 사업계획 작성, 선택)를 추가.
  - 새 `## 8. plan2027-workflow 스킬 (2027 사업계획)`: preproj 7장과 같은 소제목 구성 — 배치(전역 권장, 다른 저장소에서 작업하므로), 사전 조건(`gh` 설치·`gh auth login`, `repo` 권한; plan2027 클론, `PLAN2027_ROOT`; `[출력]`에 `pptx` 스킬), 사용법(`/plan2027-workflow 12`, 번호 없이 호출 시 Issue 제안·생성, 머리말 표), 동작 요약(6단계 이내).
  - 기존 `## 8. 적용 후 점검` → `## 9.`, `## 9. Codex에서 함께 사용하기` → `## 10.`

- [ ] **Step 2: PROJECT_OVERVIEW.md**
  - 첫 문단 스킬 나열에 plan2027-workflow 추가.
  - 구조 트리 `preproj-workflow/` 아래에 `plan2027-workflow/ └── SKILL.md  # 2027 사업계획 작성(GitHub Issue 기반) — 선택 적용`.
  - "각 파일의 역할"에 한 항목: Issue 머리말별 처리, `exec-plan`·`team-plan` md 작성, `[출력]`에서 pptx, `gh` CLI 사용(ADO 의존 없음), `/plan2027-workflow [issue-number]`로만 실행.
  - "적용 방법"에 전역 배치 권장 한 줄.

- [ ] **Step 3: 검증**

  ```bash
  grep -n '^## ' README.md        # 1~10장 연속, 8장이 plan2027-workflow
  grep -c 'plan2027-workflow' README.md PROJECT_OVERVIEW.md   # 각 1 이상
  grep -nE '@[a-z0-9.-]+\.co\.kr' README.md PROJECT_OVERVIEW.md   # 출력 없어야 함
  ```

- [ ] **Step 4: 커밋**

  ```bash
  git add README.md PROJECT_OVERVIEW.md
  git commit -m "docs: plan2027-workflow README·PROJECT_OVERVIEW 반영"
  ```
