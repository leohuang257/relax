# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Relax is a high-performance RL post-training engine for multi-modal and agentic AI, built on Ray Serve, Megatron-LM, and SGLang. It supports algorithms like GRPO, DAPO, GSPO, SAPO, and On-Policy Distillation across Qwen3/Qwen3-VL/Qwen3-Omni models.

## Common Commands

```bash
pip install -e . && pip install -r requirements.txt
make format    # pre-commit (ruff, isort, mdformat)
make lint      # flake8 + mypy on relax/
make test      # pytest tests/
pytest tests/test_foo.py::test_bar
pre-commit run --all-files
make docs-dev  # VitePress docs
```

## Architecture

Six-layer service-oriented architecture on Ray Serve:

1. **Entrypoints** (`relax/entrypoints/`) - CLI entry, Ray init, Controller launch
2. **Orchestration** (`relax/core/`) - Controller (training loop), Service (placement/lifecycle), Registry (algorithm→roles)
3. **Components** (`relax/components/`) - Ray Serve deployments: Actor, Rollout, Critic, Advantages, GenRM, ActorFwd
4. **Engine** (`relax/engine/`) - Rollout generation, rewards, router, data filters
5. **Backends** (`relax/backends/`) - Megatron training + SGLang inference
6. **Distributed** (`relax/distributed/`) - Ray actor groups, DCS weight sync

Two execution modes: **Colocate (Sync)** — Actor & Rollout time-share GPUs; **Fully Async** — independent clusters via TransferQueue.

Entry: `python relax/entrypoints/train.py [args]` — CLI from `relax/utils/arguments.py` (extends Megatron parser). Algorithm→roles: `relax/core/registry.py`.

## Project Structure

| Path | Purpose |
|------|---------|
| `relax/entrypoints/` | `train.py`, metrics/visualize entrypoints |
| `relax/core/` | Controller, Service, Registry |
| `relax/components/` | Ray Serve RL role deployments |
| `relax/engine/` | Rollout engine, pluggable rewards, router |
| `relax/backends/` | Megatron + SGLang backends |
| `relax/distributed/` | Ray placement, DCS checkpoint sync |
| `relax/agentic/` | Multi-turn agentic RL pipeline |
| `scripts/training/` | Launch scripts (primary tuning surface) |
| `scripts/entrypoint/` | `ray-job.sh` for cluster submission |
| `tests/` | Pytest suites (mirrors `relax/` layout) |
| `examples/` | End-to-end recipes (deepeyes, OPD, GenRM) |
| `skills/` | Claude Code agent/dev skills |

## Where to Look

| Task | Location |
|------|----------|
| Add reward function | `relax/engine/rewards/` |
| Register algorithm roles | `relax/core/registry.py` |
| Change training loop | `relax/core/controller.py` |
| Tune launch params | `scripts/training/` (not `arguments.py` without approval) |
| Megatron backend | `relax/backends/megatron/` |
| Weight sync (DCS) | `relax/distributed/checkpoint_service/` |

## Code Standards

- **Ruff** formatting, line width 119, double quotes, `isort` with `relax` as first-party
- Copyright header required on all `relax/` Python files: `# Copyright (c) 2026 Relax Authors. All Rights Reserved.`
- Logging: `relax.utils.logging_utils.get_logger(__name__)` only - no `print()` or `logging.getLogger()`
- No wildcard imports; explicit type annotations; heavy optional deps imported inside functions
- No GPU-CPU sync in hot paths (`.item()`, `.tolist()`, tensor printing)
- Composition over inheritance, max 2 levels deep
- Test naming: `test_<module>_<behavior>()`; GPU tests use `@pytest.mark.skipif`

## Hard Rules

- Run `pre-commit run --all-files` before committing
- Minimum change principle: only touch files/lines directly involved
- No formatting-only or unrelated code changes
- No hardcoded secrets, paths, or endpoints

## Distributed Code Rules

Scope: `relax/backends/**`, `relax/distributed/ray/**`, `relax/distributed/checkpoint_service/**`

- No global process groups at module level; always pass `process_group` explicitly
- Use `dist.get_rank(group)` not `dist.get_rank()`
- All ranks must call all-reduce; broadcast requires explicit `src`; barriers only for debugging

## Ask First

Confirm with user before modifying:

- `relax/utils/arguments.py` or `relax/backends/megatron/arguments.py` parameter parsing
- Adding new dependencies
- Controller / Service / Launcher logic
- Deleting or renaming public APIs

When unsure, leave `TODO(agent)` comment and explain constraints.

## Commits

Follow `skills/git-commit/SKILL.md`. Conventional Commits (`feat(scope):`, `fix(scope):`, `docs:`). PR checklist: pre-commit + pytest. Only create local commits, never push.
