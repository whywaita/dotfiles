# Changelog

## [v1.0.15](https://github.com/whywaita/dotfiles/compare/v1.0.14...v1.0.15) - 2026-12-23

- ci: attest release source archive by @whywaita in https://github.com/whywaita/dotfiles/pull/166

## [v1.0.14](https://github.com/whywaita/dotfiles/compare/v1.0.13...v1.0.14) - 2026-12-18

- feat(pi): add worktree lifecycle wrapper by @whywaita in https://github.com/whywaita/dotfiles/pull/146
- chore: flush public WIP changes from main by @whywaita in https://github.com/whywaita/dotfiles/pull/147
- ci: bump Songmu/tagpr from 1.21.0 to 1.21.2 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/144
- ci: bump Homebrew/actions/setup-homebrew from 2026.09.28.1 to 2026.10.12.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/145
- fix(ci): install neovim from pinned release tarball by @whywaita in https://github.com/whywaita/dotfiles/pull/154
- fix(codex): align config template with live config by @whywaita in https://github.com/whywaita/dotfiles/pull/153
- docs(agents): pin actions via workflow lockfiles by @whywaita in https://github.com/whywaita/dotfiles/pull/161
- ci: bump Homebrew/actions/setup-homebrew from 2026.10.12.1 to 2026.12.14.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/163

## [v1.0.13](https://github.com/whywaita/dotfiles/compare/v1.0.12...v1.0.13) - 2026-10-01

- ci: bump Songmu/tagpr from 1.20.1 to 1.20.2 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/131
- ci: bump Homebrew/actions/setup-homebrew from 2026.08.24.1 to 2026.08.31.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/130
- chore: update Claude Code settings, zsh PATH, and gitignore by @whywaita in https://github.com/whywaita/dotfiles/pull/132
- chore(codex): align codex config with claude code settings by @whywaita in https://github.com/whywaita/dotfiles/pull/134
- feat(codex): add worktree session wrapper by @whywaita in https://github.com/whywaita/dotfiles/pull/135
- ci: bump Songmu/tagpr from 1.20.2 to 1.20.3 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/137
- ci: bump Homebrew/actions/setup-homebrew from 2026.08.31.1 to 2026.09.13.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/138
- ci: bump Songmu/tagpr from 1.20.3 to 1.21.0 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/140
- ci: bump Homebrew/actions/setup-homebrew from 2026.09.13.1 to 2026.09.28.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/141

## [v1.0.12](https://github.com/whywaita/dotfiles/compare/v1.0.11...v1.0.12) - 2026-08-27

- ci: bump Homebrew/actions/setup-homebrew from 2026.07.29.1 to 2026.08.14.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/127
- ci: bump Homebrew/actions/setup-homebrew from 2026.08.14.1 to 2026.08.24.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/129

## [v1.0.11](https://github.com/whywaita/dotfiles/compare/v1.0.10...v1.0.11) - 2026-07-29

- feat(skills): vendor grill-with-docs and drop the design doc trio by @whywaita in https://github.com/whywaita/dotfiles/pull/121
- ci: bump actions/checkout from 7.0.0 to 7.0.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/120
- ci: bump Homebrew/actions/setup-homebrew from 097625b28a26ba4b7437926ab03b4d3bd2e6c3d1 to df4b09108a1de9d6f995fe68f302b3f68bd6d2ef by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/119
- ci: bump actions/setup-go from 6.5.0 to 7.0.0 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/118
- chore(claude): 未使用拡張の無効化と常時ロード context の削減 by @whywaita in https://github.com/whywaita/dotfiles/pull/122
- ci: bump Songmu/tagpr from 1.20.0 to 1.20.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/117
- ci: bump Homebrew/actions/setup-homebrew from 2026.07.20.1 to 2026.07.29.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/124

## [v1.0.10](https://github.com/whywaita/dotfiles/compare/v1.0.9...v1.0.10) - 2026-07-07

- ci: bump actions/checkout from 6.0.3 to 7.0.0 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/79
- ci: bump actions/cache from 5.0.5 to 6.1.0 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/82
- ci: bump actions/setup-go from 6.4.0 to 6.5.0 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/80
- fix(setup): stop masking failures under CI and skip go-tools when go is missing by @whywaita in https://github.com/whywaita/dotfiles/pull/102
- docs(readme): document setup-opencode and opencode input, drop dead setup badge by @whywaita in https://github.com/whywaita/dotfiles/pull/103
- fix(ghostty): remove scrollback-limit that capped history at ~1000 bytes by @whywaita in https://github.com/whywaita/dotfiles/pull/104
- fix(claude): render statusline separators and correct hook output by @whywaita in https://github.com/whywaita/dotfiles/pull/108
- fix: recover interrupted dein clone, pass wheel-up to mouse-aware apps, drop dead wezterm config by @whywaita in https://github.com/whywaita/dotfiles/pull/111
- fix(ci): pin setup-homebrew to SHA and check out PR merge ref for fork PRs by @whywaita in https://github.com/whywaita/dotfiles/pull/110
- fix(ci): make neovim-check actually validate config and close shellcheck/taplo gaps by @whywaita in https://github.com/whywaita/dotfiles/pull/112
- fix(nvim): repair dein bootstrap URL and non-functional LSP setup by @whywaita in https://github.com/whywaita/dotfiles/pull/107
- fix(codex): move notify to top level so notifications fire by @whywaita in https://github.com/whywaita/dotfiles/pull/106
- chore: remove orphaned common_skills directory by @whywaita in https://github.com/whywaita/dotfiles/pull/105
- fix(setup): replace pre-existing dirs safely, drop dead vim links, install global gitignore by @whywaita in https://github.com/whywaita/dotfiles/pull/114
- fix(zsh): guard missing tools, drop relative PATH entry, fix history/keybind/SHELL by @whywaita in https://github.com/whywaita/dotfiles/pull/113
- docs(agents): add recurrence-prevention rules learned from the recent bug-fix series by @whywaita in https://github.com/whywaita/dotfiles/pull/115

## [v1.0.9](https://github.com/whywaita/dotfiles/compare/v1.0.8...v1.0.9) - 2026-06-18

- feat(skills): add japanese-tech-writing skill by @whywaita in https://github.com/whywaita/dotfiles/pull/77

## [v1.0.8](https://github.com/whywaita/dotfiles/compare/v1.0.7...v1.0.8) - 2026-06-05

- feat: symlink nvim config directory by @whywaita in https://github.com/whywaita/dotfiles/pull/66
- feat: add ~/.local/bin to PATH and enable skipAutoPermissionPrompt by @whywaita in https://github.com/whywaita/dotfiles/pull/69
- ci: bump Songmu/tagpr from 1.18.2 to 1.19.0 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/68
- feat(ghostty,zsh): switch ghostty to Iceberg Light and bold the prompt by @whywaita in https://github.com/whywaita/dotfiles/pull/70
- feat(claude): add tmux pane color change on permission prompt by @whywaita in https://github.com/whywaita/dotfiles/pull/74
- ci: bump Songmu/tagpr from 1.19.0 to 1.20.0 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/72
- ci: bump actions/checkout from 6.0.2 to 6.0.3 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/71
- feat(claude): update model to claude-opus-4-6 by @whywaita in https://github.com/whywaita/dotfiles/pull/75
- fix(git): fix indentation in gitconfig by @whywaita in https://github.com/whywaita/dotfiles/pull/76

## [v1.0.7](https://github.com/whywaita/dotfiles/compare/v1.0.6...v1.0.7) - 2026-04-19
- feat: add Ghostty terminal configuration by @whywaita in https://github.com/whywaita/dotfiles/pull/62
- feat(poker-hand-review): integrate review and study modes by @whywaita in https://github.com/whywaita/dotfiles/pull/64
- ci: bump Songmu/tagpr from 1.18.1 to 1.18.2 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/61
- ci: bump actions/cache from 5.0.4 to 5.0.5 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/60

## [v1.0.6](https://github.com/whywaita/dotfiles/compare/v1.0.5...v1.0.6) - 2026-04-14
- fix(poker): add dark theme support to journal template by @whywaita in https://github.com/whywaita/dotfiles/pull/58

## [v1.0.5](https://github.com/whywaita/dotfiles/compare/v1.0.4...v1.0.5) - 2026-04-14
- refactor: reorder poker journal template sections by @whywaita in https://github.com/whywaita/dotfiles/pull/56

## [v1.0.4](https://github.com/whywaita/dotfiles/compare/v1.0.3...v1.0.4) - 2026-04-13
- feat(rules): add GitHub Actions workflow rules for all AI assistants by @whywaita in https://github.com/whywaita/dotfiles/pull/52
- feat: add poker-hand-review skill with review/study modes by @whywaita in https://github.com/whywaita/dotfiles/pull/55

## [v1.0.3](https://github.com/whywaita/dotfiles/compare/v1.0.2...v1.0.3) - 2026-04-07
- Add opencode files and common skills by @whywaita in https://github.com/whywaita/dotfiles/pull/50

## [v1.0.2](https://github.com/whywaita/dotfiles/compare/v1.0.1...v1.0.2) - 2026-04-06
- feat(skill): add conflict detection and CI verification to commit-push-pr by @whywaita in https://github.com/whywaita/dotfiles/pull/47

## [v1.0.1](https://github.com/whywaita/dotfiles/compare/v1...v1.0.1) - 2026-04-06
- ci: add tagpr workflow for automatic semver tagging by @whywaita in https://github.com/whywaita/dotfiles/pull/45

## [](https://github.com/whywaita/dotfiles/commits/v1) - 2026-04-06
- Refactor in 2025 by @whywaita in https://github.com/whywaita/dotfiles/pull/3
- Refactor CI in 2025 by @whywaita in https://github.com/whywaita/dotfiles/pull/5
- ci: bump actions/checkout from 4.3.1 to 6.0.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/4
- ci: bump denoland/setup-deno from 2.0.2 to 2.0.3 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/6
- Move pwd to left in zsh by @whywaita in https://github.com/whywaita/dotfiles/pull/8
- Show full path by @whywaita in https://github.com/whywaita/dotfiles/pull/9
- Show git branch in zsh by @whywaita in https://github.com/whywaita/dotfiles/pull/10
- ci: bump actions/cache from 4.2.3 to 5.0.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/11
- feat: add Claude Code configuration by @whywaita in https://github.com/whywaita/dotfiles/pull/12
- Drop allow_tools by @whywaita in https://github.com/whywaita/dotfiles/pull/13
- Add testing for CLAUDE by @whywaita in https://github.com/whywaita/dotfiles/pull/14
- refactor(claude): replace git checkout with git switch by @whywaita in https://github.com/whywaita/dotfiles/pull/15
- feat(claude): add GPG signing support to commit-push-pr by @whywaita in https://github.com/whywaita/dotfiles/pull/16
- refactor(claude): simplify GPG signing check steps by @whywaita in https://github.com/whywaita/dotfiles/pull/17
- Add mdp files https://github.com/masawada/mdp by @whywaita in https://github.com/whywaita/dotfiles/pull/18
- Fix a title format by @whywaita in https://github.com/whywaita/dotfiles/pull/19
- Add Claude code's skill for git worktree by @whywaita in https://github.com/whywaita/dotfiles/pull/20
- Add guideline for worktree-impl by @whywaita in https://github.com/whywaita/dotfiles/pull/21
- Add dot_codex by @whywaita in https://github.com/whywaita/dotfiles/pull/22
- Configure restrict in zunda by @whywaita in https://github.com/whywaita/dotfiles/pull/23
- Fix a signed commit by @whywaita in https://github.com/whywaita/dotfiles/pull/24
- Set plansDirectory in claude by @whywaita in https://github.com/whywaita/dotfiles/pull/25
- ci: bump actions/cache from 5.0.1 to 5.0.2 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/26
- ci: bump actions/checkout from 6.0.1 to 6.0.2 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/27
- feat(skills): add agent-browser skill by @whywaita in https://github.com/whywaita/dotfiles/pull/28
- YUKI.N> by @whywaita in https://github.com/whywaita/dotfiles/pull/29
- Reduce running workflow by @whywaita in https://github.com/whywaita/dotfiles/pull/30
- Add create-design-docs skill in claude / codex by @whywaita in https://github.com/whywaita/dotfiles/pull/32
- Add rename-plan-file.sh by @whywaita in https://github.com/whywaita/dotfiles/pull/33
- ci: bump actions/cache from 5.0.2 to 5.0.3 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/31
- Add git-wt by @whywaita in https://github.com/whywaita/dotfiles/pull/34
- fix(zsh): exclude Tailscale SSH from hostname prompt by @whywaita in https://github.com/whywaita/dotfiles/pull/35
- Add AGENTS.md by @whywaita in https://github.com/whywaita/dotfiles/pull/36
- feat: Claude/Codex に signed commit ルールを追加 by @whywaita in https://github.com/whywaita/dotfiles/pull/37
- ci: bump denoland/setup-deno from 2.0.3 to 2.0.4 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/39
- ci: bump actions/cache from 5.0.3 to 5.0.4 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/38
- feat(codex): port dig and design-to-spec skills to Codex by @whywaita in https://github.com/whywaita/dotfiles/pull/40
- feat: add dig and design-to-spec skills for Claude Code by @whywaita in https://github.com/whywaita/dotfiles/pull/41
- feat(claude): update settings and add statusline script by @whywaita in https://github.com/whywaita/dotfiles/pull/42
- feat(claude): enable showClearContextOnPlanAccept by @whywaita in https://github.com/whywaita/dotfiles/pull/43
- feat: setup.shをモジュール分割しreusable workflowを追加 by @whywaita in https://github.com/whywaita/dotfiles/pull/44

## [v1.0.0](https://github.com/whywaita/dotfiles/commits/v1.0.0) - 2026-04-06
- Refactor in 2025 by @whywaita in https://github.com/whywaita/dotfiles/pull/3
- Refactor CI in 2025 by @whywaita in https://github.com/whywaita/dotfiles/pull/5
- ci: bump actions/checkout from 4.3.1 to 6.0.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/4
- ci: bump denoland/setup-deno from 2.0.2 to 2.0.3 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/6
- Move pwd to left in zsh by @whywaita in https://github.com/whywaita/dotfiles/pull/8
- Show full path by @whywaita in https://github.com/whywaita/dotfiles/pull/9
- Show git branch in zsh by @whywaita in https://github.com/whywaita/dotfiles/pull/10
- ci: bump actions/cache from 4.2.3 to 5.0.1 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/11
- feat: add Claude Code configuration by @whywaita in https://github.com/whywaita/dotfiles/pull/12
- Drop allow_tools by @whywaita in https://github.com/whywaita/dotfiles/pull/13
- Add testing for CLAUDE by @whywaita in https://github.com/whywaita/dotfiles/pull/14
- refactor(claude): replace git checkout with git switch by @whywaita in https://github.com/whywaita/dotfiles/pull/15
- feat(claude): add GPG signing support to commit-push-pr by @whywaita in https://github.com/whywaita/dotfiles/pull/16
- refactor(claude): simplify GPG signing check steps by @whywaita in https://github.com/whywaita/dotfiles/pull/17
- Add mdp files https://github.com/masawada/mdp by @whywaita in https://github.com/whywaita/dotfiles/pull/18
- Fix a title format by @whywaita in https://github.com/whywaita/dotfiles/pull/19
- Add Claude code's skill for git worktree by @whywaita in https://github.com/whywaita/dotfiles/pull/20
- Add guideline for worktree-impl by @whywaita in https://github.com/whywaita/dotfiles/pull/21
- Add dot_codex by @whywaita in https://github.com/whywaita/dotfiles/pull/22
- Configure restrict in zunda by @whywaita in https://github.com/whywaita/dotfiles/pull/23
- Fix a signed commit by @whywaita in https://github.com/whywaita/dotfiles/pull/24
- Set plansDirectory in claude by @whywaita in https://github.com/whywaita/dotfiles/pull/25
- ci: bump actions/cache from 5.0.1 to 5.0.2 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/26
- ci: bump actions/checkout from 6.0.1 to 6.0.2 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/27
- feat(skills): add agent-browser skill by @whywaita in https://github.com/whywaita/dotfiles/pull/28
- YUKI.N> by @whywaita in https://github.com/whywaita/dotfiles/pull/29
- Reduce running workflow by @whywaita in https://github.com/whywaita/dotfiles/pull/30
- Add create-design-docs skill in claude / codex by @whywaita in https://github.com/whywaita/dotfiles/pull/32
- Add rename-plan-file.sh by @whywaita in https://github.com/whywaita/dotfiles/pull/33
- ci: bump actions/cache from 5.0.2 to 5.0.3 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/31
- Add git-wt by @whywaita in https://github.com/whywaita/dotfiles/pull/34
- fix(zsh): exclude Tailscale SSH from hostname prompt by @whywaita in https://github.com/whywaita/dotfiles/pull/35
- Add AGENTS.md by @whywaita in https://github.com/whywaita/dotfiles/pull/36
- feat: Claude/Codex に signed commit ルールを追加 by @whywaita in https://github.com/whywaita/dotfiles/pull/37
- ci: bump denoland/setup-deno from 2.0.3 to 2.0.4 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/39
- ci: bump actions/cache from 5.0.3 to 5.0.4 by @dependabot[bot] in https://github.com/whywaita/dotfiles/pull/38
- feat(codex): port dig and design-to-spec skills to Codex by @whywaita in https://github.com/whywaita/dotfiles/pull/40
- feat: add dig and design-to-spec skills for Claude Code by @whywaita in https://github.com/whywaita/dotfiles/pull/41
- feat(claude): update settings and add statusline script by @whywaita in https://github.com/whywaita/dotfiles/pull/42
- feat(claude): enable showClearContextOnPlanAccept by @whywaita in https://github.com/whywaita/dotfiles/pull/43
- feat: setup.shをモジュール分割しreusable workflowを追加 by @whywaita in https://github.com/whywaita/dotfiles/pull/44
