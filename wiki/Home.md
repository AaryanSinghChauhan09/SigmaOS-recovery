# SigmaOS-recovery

Provides a minimal recovery mode for a broken SigmaOS install: - recovery profiles (console, networking, graphical-fallback) - a guided checklist of diagnostic/repair steps with pass/fail state - snapshot & restore of user/system config files (dotfiles, fstab, network configs) to/from a recovery partition - boot-entry inspection (via injectable backend)

## Overview

`SigmaOS-recovery` — Provides a minimal recovery mode for a broken SigmaOS install: - recovery profiles (console, networking, graphical-fallback) - a guided checklist of diagnostic/repair steps with pass/fail state - snapshot & restore of user/system config files (dotfiles, fstab, network configs) to/from a recovery partition - boot-entry inspection (via injectable backend). It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
