# GrayCodeAI Homebrew Tap

Official Homebrew tap for [Reflect](https://github.com/GrayCodeAI/reflect) — the terminal AI coding agent by [GrayCode AI](https://graycodeai.com).

## Install

```bash
brew install GrayCodeAI/tap/reflect
```

Or tap first:

```bash
brew tap GrayCodeAI/tap
brew install reflect
```

## Formula verification

Every formula update is generated from Cosign-verified `checksums.txt` artifacts published on [GrayCodeAI/reflect Releases](https://github.com/GrayCodeAI/reflect/releases) using `packaging/homebrew/generate-formula.py`.

CI audits, installs and tests the formula on Linux and macOS. Run
`brew test GrayCodeAI/tap/reflect` after installation to check the installed
version, help output and Bash, Zsh and Fish completion files.
