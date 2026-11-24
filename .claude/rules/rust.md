---
paths:
  - "**/*.rs"
  - "**/Cargo.toml"
---

# Rust 코드 규칙

<!-- 예시 규칙입니다. 팀 컨벤션에 맞게 수정하세요.
     std 기반 일반 애플리케이션(서버·CLI) 기준입니다. lint 엄격도와
     에러 crate 선택은 프로젝트에 맞게 조정하세요. -->

## unsafe

- `unsafe` 코드를 작성하지 마라. 새 crate에는 아래 lint 설정으로 `unsafe_code = "forbid"`를 건다.
- 컴파일 오류(borrow checker, lifetime, Send/Sync)를 `unsafe`, `transmute`, `mem::forget`,
  `Box::leak`, `static mut`로 우회하지 마라. 소유권 구조를 바꿔 해결하고, 안 되면 멈추고 물어라.
- FFI 등으로 `unsafe`가 불가피하면 사용자 승인을 먼저 받아라. 승인된 경우:
  - 전용 모듈/crate로 격리하고 safe API로 감싸라.
  - 모든 `unsafe` 블록 위에 `// SAFETY:` 주석으로 성립 조건을 적고, `unsafe fn`에는 `# Safety` 문서를 달아라.
  - 블록 하나에는 unsafe 연산 하나만 두고, `cargo +nightly miri test`로 검증하라.

## 패닉과 에러 처리

- 테스트 외 코드에서 `unwrap()`, `panic!`, `todo!`, `unimplemented!`를 쓰지 마라.
- `expect("...")`는 실패가 불가능한 불변식에만 쓰고, 메시지에 그 불변식을 적어라.
- 실패 가능한 함수는 `Result`를 반환하고 `?`로 전파하라. 에러를 `let _ =`나 `.ok()`로 버리지 마라.
- 라이브러리 crate는 `thiserror` 기반 에러 enum, 바이너리 crate는 `anyhow` + `.context()`를 쓴다.

## 정수·변환·인덱싱

- 축소·부호 변환에 `as`를 쓰지 마라. `From`/`TryFrom`을 써라.
- 외부 입력에서 온 값의 산술은 `checked_*`/`saturating_*`/`wrapping_*`로 의도를 명시하라.
- 외부 입력에서 온 인덱스·범위는 `[]` 대신 `.get()`으로 접근하라.

## 동시성

- `.await`를 넘어 `std::sync::Mutex`/`RwLock` 가드를 들고 있지 마라.
- 전역 상태는 `static mut` 대신 `OnceLock`/`LazyLock`/atomic을 써라.
- `unsafe impl Send/Sync`를 작성하지 마라.

## 경계 입력과 비밀 정보

- 외부 입력(파일·네트워크·CLI·env)은 경계에서 검증해 타입(newtype/enum)으로 변환한 뒤 내부로 넘겨라.
- 비밀 값(토큰·비밀번호·키)은 로그와 에러 메시지, `Debug` 출력에 남기지 마라.
- 외부 입력으로 경로·명령을 조립하지 마라. `Command`는 셸 문자열이 아니라 인자 배열로 호출하라.

## 의존성

- 새 crate 추가는 사용자 승인을 받아라. 표준 라이브러리나 기존 의존성으로 되면 추가하지 마라.
- 의존성을 추가·갱신하면 `cargo audit`(또는 `cargo deny check`)를 실행하라.
- 바이너리 crate의 `Cargo.lock`은 커밋한다.

## lint

- lint를 통과시키려고 `#[allow(...)]`를 추가하지 마라. 꼭 필요하면
  `#[expect(lint, reason = "...")]`로 사유를 남겨라.
- 새 crate(workspace)의 `Cargo.toml`에 아래 설정을 넣어라. 기존 설정이 있으면 그것이 우선한다.

```toml
[lints.rust]
unsafe_code = "forbid"

[lints.clippy]
unwrap_used = "deny"
panic = "deny"
todo = "deny"
unimplemented = "deny"
dbg_macro = "deny"
mem_forget = "deny"
cast_possible_truncation = "deny"
cast_sign_loss = "deny"
cast_possible_wrap = "deny"
await_holding_lock = "deny"
```

- 테스트 코드는 위 lint의 예외다. workspace 루트의 `clippy.toml`에 아래 설정을 넣어라.

```toml
allow-unwrap-in-tests = true
allow-panic-in-tests = true
```

## 네이밍·파일

- 모듈 파일명은 snake_case다(공통 규칙의 kebab-case 예외). 패키지명은 kebab-case.
- 도메인 용어는 영어로 번역해 사용하라(로마자 표기 금지).

## 완료 기준

- `cargo fmt --check`, `cargo clippy --all-targets --all-features -- -D warnings`,
  `cargo test`가 모두 통과해야 완료다.
