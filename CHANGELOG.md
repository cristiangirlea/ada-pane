# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.1.0] - 2026-12-01

The first release: Ada's side pane for Claude Code, installed from this repository as its own
marketplace.

### Added

- The pane opens at session start and on `/ada`, with four views: Session (context, plan limit,
  turn time, recent tool calls, the working tree and one suggested action), Agent (the turn's
  loop between the model and the tools, its model requests, cache reads and what fills the
  context), Repo (the branch, its pull request and checks, links, and, with an hrn that answers
  per repository, what was delivered here, its hrn runs and the week's top repositories) and You
  (`hrn bot stats`).
- The `watch_address` option: in the terminal, the Repo view links to a running `hrn watch` at
  that address on this computer (default `127.0.0.1:8089`).
- Session event metadata (time, session, kind, tool name, ok or error) is recorded for hrn under
  `claude-sessions/` in the hrn home, rotated at 1 MiB; never a prompt, an answer or a command.
- The You view reads `hrn bot stats --json`, which folds new runs into the ledger before it
  answers (hrn from `8c26cd99` on; an older hrn shows the ledger as last folded).
- Released under the MIT licence.

[Unreleased]: https://github.com/cristiangirlea/ada-pane/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/cristiangirlea/ada-pane/commits/v0.1.0
