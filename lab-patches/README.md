# Paperclip 버전별 패치

이 브랜치는 공개 원본과 함께 검증한 패치를 보관한다. 패치의 기준은 아래 릴리스다. 브랜치 루트에 있는 서버는 패치 보관을 시작할 때의 upstream master이며 아래 절차를 거쳐야 해당 수정이 들어간다.

## v2026.1221.0 · 검토 인계 시 시작 요청 보존

- [수정 파일과 회귀 시험](v2026.1221.0/0001-review-handoff.patch) · [관련 이슈 #13532](https://github.com/paperclipai/paperclip/issues/13532) · [원안 #23178](https://github.com/paperclipai/paperclip/pull/23178) · [선행안 #18951](https://github.com/paperclipai/paperclip/pull/18951)
- 담당자 변경 직후 종료 중인 기존 실행이 프로세스나 환경을 점유하면 새 검토자에게 갈 유일한 시작 요청이 생략될 수 있다. 해당 인계가 중단한 실행 ID가 점유자와 일치하고, 현재 담당자에게 보내는 시스템 배정이며 별도 복구 결정이 없을 때에만 기존 대기열에 보관한다.
- 기존 자원 해제와 대기열 재검사 경로가 승격을 맡는다. 이전 사용자 중단, 다른 실행, 담당자 변경, 보완·승인 조건을 우회하지 않는다. 이미 생략된 과거 요청을 일괄 재실행하지 않는다. 스키마나 타이머 변경은 없다.
- 원안의 시험과 동작을 기준 릴리스에 맞추고 배정 종류·담당자·종료 실행의 일치 조건과 지연 반환, 담당 변경 시험을 보강했다. 원본과 수정은 저장소의 MIT 라이선스를 따른다.

## v2026.1221.0 · 같은 검토 단계의 재제출 구분

- [두 번째 수정과 회귀 시험](v2026.1221.0/0002-review-attempt.patch)을 첫 패치 다음에 적용한다. 같은 담당자가 같은 단계에서 새 판본을 검토할 때 이전 시도의 취소된 자동 복구를 새 시도의 실패로 처리할 수 있었다.
- 배정과 복구 요청에 기존 단계 시도 ID를 전달한다. 두 ID가 있고 서로 다를 때만 직전 시도의 실행을 복구 판단에서 제외한다. 같은 시도이거나 과거 저장본에 ID가 없으면 기존 처리 방식을 유지한다. 새 타이머나 DB 변경은 없다.

## v2026.1221.0 · 구판에서 시작한 검토의 재제출

- [세 번째 수정과 회귀 시험](v2026.1221.0/0003-prior-decision.patch)을 두 번째 패치 다음에 적용한다. 시도 ID가 없는 이전 실행 중 담당자 변경으로 취소된 건에 한해, 같은 조직·과제·단계·담당자의 직전 보완 판정을 실제로 저장한 실행인지 확인한다.
- 기존 판정과 실행 ID까지 일치하면 종료한 검토로 구분한다. 판정이 없거나 실행이 다르면 기존 차단 처리를 유지한다. 과거 과제 상태나 판정, 권한을 수정하지 않는다.

## 재현

Node.js 24와 pnpm 9.15.4를 사용한다. 운영 데이터와 자격증명을 연결하지 않은 새 작업 사본에서 실행한다. 테스트용 임시 디렉터리도 Git 저장소 밖에 둔다.

```sh
git clone --branch lab/patches https://github.com/winehouse8/paperclip.git paperclip-patches
cd paperclip-patches
git remote add upstream https://github.com/paperclipai/paperclip.git
git fetch upstream tag v2026.1221.0
test "$(git rev-parse 'v2026.1221.0^{commit}')" = f5ed6c430eaae358e0312eaaebfc5c9ea036c9d7
git worktree add -b lab/review-handoff ../paperclip-fixed v2026.1221.0
git -C ../paperclip-fixed am --committer-date-is-author-date "$PWD/lab-patches/v2026.1221.0/0001-review-handoff.patch"
git -C ../paperclip-fixed am --committer-date-is-author-date "$PWD/lab-patches/v2026.1221.0/0002-review-attempt.patch"
git -C ../paperclip-fixed am --committer-date-is-author-date "$PWD/lab-patches/v2026.1221.0/0003-prior-decision.patch"
cd ../paperclip-fixed
test "$(git rev-parse 'HEAD^{tree}')" = 57a63934b3b2b15299864155ae5f9e6fdb006fb3
pnpm install --frozen-lockfile
node scripts/ensure-plugin-build-deps.mjs
pnpm --filter @paperclipai/paperclip-runner run build:typescript
pnpm --dir server exec tsc -p tsconfig.build.json
pnpm --dir server exec vitest run src/__tests__/heartbeat-process-recovery-part-1.test.ts -t 'starts the next participant once|promotes only the new assignee|keeps a wake skipped|does not start the old reviewer'
pnpm --dir server exec vitest run src/__tests__/heartbeat-process-recovery-part-3.test.ts -t 'prior review attempt'
```

검증 기준은 수정 전 실패의 재현, 해제 전 실행 0회, 해제 후 새 담당자의 동일 요청 1회, 담당이 철회된 경우 실행 0회다. 전체 복구 시험은 동일 디렉터리의 part-1부터 part-4까지 네 파일과 대기열 모듈 시험을 함께 실행한다. 새 버전에 적용할 때는 먼저 원본의 회귀 시험으로 수정이 여전히 필요한지 확인한다. 커밋 정보가 달라도 위 Git 트리는 일치해야 한다.
