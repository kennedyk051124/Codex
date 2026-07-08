# Estate Administration Codex Agent Suite

A privacy-first Codex project for organizing estate and trust administration work.

This repository contains project instructions in `AGENTS.md`, project-scoped custom agents in `.codex/agents/`, reusable workflow skills in `.agents/skills/`, review gates and privacy rules in `docs/`, neutral CSV templates in `templates/`, and a local validation script.

## Important limits

This suite supports administrative preparation. It does not replace a lawyer, CPA, court, register, custodian, appraiser, or financial institution. Agents must not make final legal conclusions, sign documents, transfer assets, select tax elections, liquidate accounts, or authorize distributions.

## Privacy

This public repository contains no case-specific names, account numbers, balances, tax IDs, addresses, beneficiary data, statements, scans, or legal documents. Keep live case material outside the repository or in a private encrypted workspace.

## Installation

1. Copy or clone this repository into a private working environment.
2. Keep `AGENTS.md`, `.codex/agents/`, and `.agents/skills/` at the repository root.
3. Place live records in a private folder excluded from version control.
4. Run `python scripts/validate_suite.py`.
5. Start Codex from the repository root and explicitly ask it to spawn the specialized agents needed for the task.

## Example orchestration prompt

> Review the current estate-administration workspace. Spawn the asset reconciler, deadline manager, document controller, retirement-options auditor, CPA-handoff agent, legal-issue spotter, and QA auditor. Wait for all agents. Return one consolidated action plan with missing records, inconsistencies, deadlines, review gates, and items requiring counsel or CPA approval. Do not change files until I approve the plan.
