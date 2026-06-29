# CLAUDE.md — Shopify Demo App

Workspace cho Shopify Demo App. File này cung cấp hướng dẫn cho Claude Code khi làm việc với các subproject trong workspace.

## Workflow

Workspace này sử dụng quy trình phát triển 4 pha từ megamind-ai-boilerplate:

1. **Explore Story** (`/explore-story`) — nghiên cứu tính khả thi, viết user story
2. **Create Test Case** (`/create-test-case`) — tạo manual test cases
3. **Implement** (`/sp-brainstorming ... read @US and @TC`) — brainstorm → plan → TDD
4. **Verify & Sync** (`/self-test`) — chạy test cases, sync docs

## Subprojects

Workspace này gồm các dự án con, mỗi dự án có git repo riêng:

| Folder | Repo | Stack | Claude setup |
|--------|------|-------|--------------|
| `backend/` | https://github.com/huukiennk2041-sudo/shopify-demo-be | (Repo trống — chưa có code) | — |
| `frontend/` | https://github.com/huukiennk2041-sudo/shopify-demo | (Repo trống — chưa có code) | — |

### Tổng quan từng subproject

#### `backend/` — Shopify Demo Backend
Repo hiện tại trống. Chưa có package.json hay code nào. Cần khởi tạo project (NestJS, Express, hoặc framework khác) trước khi bắt đầu phát triển.

#### `frontend/` — Shopify Demo Frontend
Repo hiện tại trống. Chưa có package.json hay code nào. Cần khởi tạo project (Next.js, Remix, hoặc framework khác) trước khi bắt đầu phát triển.

### Mối tương quan giữa các subprojects

- `backend/` sẽ cung cấp API cho `frontend/`.
- `frontend/` sẽ gọi backend qua API URL cấu hình trong `.env`.
- Cả hai độc lập về deployment, release riêng.

> **Lưu ý:** Cả hai repo hiện đang trống. Phần phân tích này sẽ cần cập nhật lại sau khi có code thực tế.

## Commit rules cho workspace

- Commit trong workspace chỉ chứa thay đổi về scaffold (`.claude/`, `docs/`, config shared).
- Commit trong subproject: `cd <subproject>/` rồi commit ở đó (có git repo riêng).
- Không auto-commit.

## Workflow rules that override defaults

1. **This workflow owns manual tests only.** Unit tests and E2E specs are owned by `sp-test-driven-development` during Phase 3. Phase 1/2/4 skills do not read, write, or run them.
2. **Human review is mandatory between phases.** Each phase stops and waits. Phase 1 waits for PO validation before Phase 2.
3. **Tests before code** in Phase 3 — enforced by `sp-test-driven-development`.
4. **Phase 3 brainstorming MUST read both US-*.md and TC-*.md.** Both files are required input. The spec self-review must cross-check against every TC ID.
5. **`/self-test` picks its mode per story.** Browser (UI) or Integration (backend, real HTTP + DB, no mocks). Mixed stories use both.
6. **`/self-test` uses real data.** No mocks, no stubs. Integration mode does not auto-clean — dirty environment = stop and ask human.
7. **`/self-test` never halts on first failure.** Run all cases, record individually, then compute verdict.
8. **`/self-test` is the only skill that flips story to `DONE`.** One FAIL = stays `DRAFT`. Regression on `DONE` story = drop to `DRAFT` + tag REGRESSION.
9. **`/self-test` syncs docs in the same run.** Reconcile story + TC + indexes with shipped code. Re-run updated cases.
10. **`explore-story` feasibility is a hard-stop gate.** BLOCKED = no file written, return proof.
11. **`explore-story` splits only when needed.** INVEST checklist. Never split along FE/BE layers.
12. **`explore-story` captures open questions at end of story file, not in chat.** Business-logic only. Human owns the PO loop.
13. **`create-test-case` never explores or invents.** Missing info = stop and route back to `/explore-story`.
14. **Test case IDs are section-prefixed.** `-H01` HAPPY, `-E01` EDGE, `-R01` ERROR. Append-only, never renumber.
15. **`/self-test` detects default branch dynamically.** Never hardcode `master` or `main`.
16. **`/self-test` runs in ordered re-runnable checkpoints.** A→B→C→D→E→F. Crash-safe, resume from first incomplete.
17. **No auto-commit anywhere.** User controls when to commit.
