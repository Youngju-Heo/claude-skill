# plan2027-workflow 스킬 설계

## 원 요청

> .claude\skills\preproj-workflow\SKILL.md
> 내용을 기반으로 github 기반 plan2027 프로젝트
> https://github.com/Youngju-Heo/plan2027 로 타겟하며
> 주된 내용은 2027년 사업계획을 작성하는 skill 을 만들고 싶어요. skill 이름은 plan2027-workflow

## 목적

부서의 2027 사업계획을 두 갈래로 작성한다.

1. **경영진 공유용 부서 사업계획** (`exec-plan/`)
2. **부서 내부 업무계획** (`team-plan/`) — 1번의 과제를 실행 단위로 푼 것

작업 단위는 GitHub Issue이며, 중간 자료는 모두 markdown으로 정리·보관하고 최종본만
pptx로 만든다. 사용자 혼자 쓰는 저장소다.

- 비목표: Projects 보드, sub-issue 계층, 코드 개발(`dev-workflow` 연계), 메일 발송,
  양식(pptx)의 채울 항목 정의(양식은 검토용이며 바뀔 수 있음).
- 실패로 볼 것: 확인 없이 Issue를 만들거나 닫는 것, 사내 정보가 공개 저장소
  (claude-skill)의 스킬 본문에 들어가는 것, 중간 자료를 pptx로만 남기는 것.

## 접근 방식

| 안 | 내용 | 판단 |
|---|---|---|
| **A (채택)** | preproj-workflow 뼈대로 독립 SKILL.md를 claude-skill에 추가, ADO 부분을 `gh` CLI로 교체 | preproj와 상호 영향 없음, 기존 배치·사용 방식 유지 |
| B | preproj를 일반화해 ADO/GitHub 겸용 | 1년짜리 작업 때문에 운영 중인 스킬을 건드림 — 과함 |
| C | 스킬을 plan2027(비공개) 저장소 `.claude/skills/`에 둠 | 사내 용어를 쓸 수 있으나 배포 체계 밖, 해당 폴더에서만 보임 |

사용자가 A를 선택했다. 양식 특화 내용이 필요해지면 plan2027 저장소 쪽 문서
(`reference/` 안의 안내 md)에 둔다.

## 대상 환경

- 저장소: `https://github.com/Youngju-Heo/plan2027` (비공개)
- 로컬 클론: 환경변수 `PLAN2027_ROOT`, 없으면 `C:\work\plan2027`
- 도구: `gh` CLI (현재 토큰 범위 `repo`로 충분). ADO·`ado.ps1` 의존 없음.

## 작업 단위와 상태

| ADO(preproj) | plan2027 |
|---|---|
| Task | GitHub Issue |
| To Do / Doing / Done | open / open + `doing` 라벨 / closed |
| Task 댓글 | Issue 댓글 |
| Description | Issue 본문 |

- 호출: `/plan2027-workflow [issue-number]`, `disable-model-invocation: true`.
- 번호 없이 호출하면 머리말 붙은 제목·본문을 제안하고 **확인 후** Issue를 만든다
  (preproj와 다른 점 — 1인 사용이라 허용, 사용자 동의).
- `doing` 라벨이 없으면 처음 쓸 때 확인 후 만든다.
- 부모 Issue 확인은 하지 않는다. 저장 위치는 머리말과 대상 문서로 정해진다.

## 머리말

| 머리말 | 입력 | 처리 | 산출물 |
|---|---|---|---|
| `[메일]` | `*.eml` (`mail/` 루트에 놓인 것 포함) | preproj `[메일]`과 동일: 상대방 폴더에 원본·첨부 저장, `summary.md` 누적. 회신 초안은 요청 시에만 | `mail/yymmdd-{발신자}-{제목}/` |
| `[자료수집]` | Issue 본문·사용자 지시·받은 파일 | 실적·방침·시장 자료 등 수집, 원본 보관과 md 정리 | `reference/` |
| `[미팅]` | 미팅 폴더의 메모·자료 | 정리·요약 | `meeting/yymmdd-{대상}-{제목}/summary.md` |
| `[초안]` | `reference/` `mail/` `meeting/` 자료 | 대상 문서(exec/team)의 md 작성·보강 | `exec-plan/` 또는 `team-plan/` |
| `[검토반영]` | 피드백(메일·미팅·지시) | md에 반영, 반영 내역을 결과 댓글에 기록 | 위와 같음 |
| `[출력]` | 대상 문서 md + 양식 pptx | `pptx` 스킬로 생성. 양식 위치는 매번 묻는다 | `output/yymmdd-{exec-plan\|team-plan}.pptx` |

- `mail/` 루트에 메일 클라이언트가 저장한 eml(`yyyymmdd_hhmmss_발신자(주소)_제목.eml`)이
  있으면, 상대방 폴더로 옮기고 preproj 형식(`yymmdd-hhmm-in-{제목}.eml`)으로 이름을
  바꾸는 것을 준비 단계 확인에 포함한다.
- 메일 첨부는 `attachments/`에만 둔다. `reference/`로 복사하지 않는다(대용량 바이너리
  중복 방지). 양식으로 쓸 첨부는 `[출력]`에서 그 경로를 지정받는다.
- `exec-plan/` `team-plan/`의 파일 구성은 양식이 확정되지 않았으므로 고정하지 않는다.
  해당 폴더가 비어 있을 때의 첫 `[초안]`에서 파일 구성을 제안·확인받고, 이후에는
  기존 구성을 따른다.
- (구현자 판단) `team-plan`을 다루는 `[초안]`·`[검토반영]`에서는 `exec-plan`의 과제
  중 `team-plan`에 대응 항목이 없는 것을 보고만 한다(자동 수정 없음).
- `[출력]`은 `pptx` 스킬이 없으면 중단하고 알린다. pptx는 덮어쓰지 않고 날짜를 붙여
  누적한다. 같은 날 재출력이면 `-02` 순번을 붙인다.

## 흐름 (preproj 대응)

1. **사전 확인**: `gh auth status`, 클론 위치(`git -C <root>`), 미커밋 변경 확인.
   깨끗하면 `git pull`(원격에 커밋이 없으면 건너뜀). 원격 저장소는 클론의
   `origin`에서 `gh` 대상(`-R`)을 정한다.
2. **Issue 확인**: `gh issue view {n} --comments`로 제목·본문·댓글·라벨 조회.
3. **준비**: 대상 폴더, 머리말, `doing` 라벨 부착을 한 번에 확인받는다.
4. **머리말별 처리** (위 표).
5. **기록**: 변경 파일 목록·크기 확인 → 바이너리가 있고 `.gitattributes`에 LFS 규칙이
   없으면 경고 → main 직접 커밋(`docs: #{n} 제목`, 경로 지정 `git add`) → push →
   push마다 Issue 결과 댓글(커밋 메시지, 요약, 파일 경로). 한글 인코딩 문제를 피하려고
   댓글·본문은 UTF-8 파일을 `--body-file`로 넘긴다.
6. **완료**: 확인 후 `doing` 라벨 제거 + `gh issue close`. `[메일]`은 대응 종료 시에만.
   닫기 전에 Issue 본문이 부실하면 결과 요약 초안을 확인받아 덧붙인다(preproj와 동일).
   닫은 뒤 상태를 재조회한다.

## 제약

- 수정 가능: 대상 Issue의 제목·본문·댓글·`doing` 라벨·open/closed. 확인 후 Issue 생성과
  `doing` 라벨 생성.
- Issue 삭제, 다른 Issue 수정, 메일 발송 금지.
- 사용자 확인 없이 Issue 상태·제목이나 폴더 구조를 바꾸지 않는다.

## 주요 네이밍

| 대상 | 이름 |
|---|---|
| 스킬 | `plan2027-workflow` (`.claude/skills/plan2027-workflow/SKILL.md`) |
| 환경변수 | `PLAN2027_ROOT` |
| 진행 중 라벨 | `doing` |
| 문서 폴더 | `exec-plan/` `team-plan/` `reference/` `meeting/` `mail/` `output/` |

## 문서 갱신

- README.md: preproj 장 뒤에 plan2027-workflow 장 추가(배치·사전 조건·사용법·동작 요약),
  이후 장 번호 조정, 첫머리 구성 목록에 추가.
- PROJECT_OVERVIEW.md: 구조 트리·각 파일 역할·적용 방법에 추가.
- Codex용(`.agents/`)은 preproj도 이식하지 않았으므로 대상 아님.

## 공개 저장소 주의

스킬·문서에 메일 발신자, 양식 파일명·내용, 사업계획 내용 등 사내 정보를 넣지 않는다.
push 전 고유명사를 grep으로 확인한다.
