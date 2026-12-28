# ClipNest

Local-first screenshot organizer for Windows with an on-device AI. Tauri: Rust in `src-tauri/`, React and TypeScript in `src/`. Public repo.

## Read first
- `docs/architecture.md`: layout and how the parts fit. `docs/decisions.md`: why, with measurements. `ROADMAP.md`: what is planned.

## Commands
Needs Rust (MSVC), Visual Studio 2022 C++ Build Tools, Node 22+ and pnpm 11.
```bash
pnpm install
pnpm tauri dev --config '{"identifier":"com.clipnest.dev"}'   # own data folder, never touches an installed copy's library
pnpm lint && pnpm format:check && pnpm typecheck && pnpm test
cd src-tauri && cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test
```
If the build fails with `LNK1104: cannot open file`, the folder path is too long: work from a short path.

## Rules
- Local-first: no new network calls, telemetry or accounts without an issue first.
- Use the design tokens in `src/index.css`, not raw colours. Check UI changes in light and dark.
- Comments say why, not what. Formatting is automatic.
- User-visible changes go in `CHANGELOG.md` under Unreleased.
- Branch from `main`, Conventional Commits, one change per pull request.
- No personal data, local paths or secrets in code, tests or screenshots.
