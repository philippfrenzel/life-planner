# Life Planner — Zielbild- & Lebensphasen-Planer

An [OpenClaw](https://openclaw.com) skill and [ayaiay.org](https://ayaiay.org) pack for structured life goal and financial planning.

## What it does

Guides you through a 5-phase structured dialog to capture, prioritize, and plan your life goals:

1. **Lebenssituation** — Current life situation (age, income, family, savings)
2. **Zielerfassung** — Goal capture (house, retirement, education, FIRE, etc.)
3. **Cashflow-Analyse** — Income, expenses, assets, existing pension provisions
4. **Priorisierung & Konflikte** — Feasibility check, conflict resolution, trade-off scenarios
5. **Planausgabe** — Markdown report + machine-readable JSON export

## Context

Default context is **Switzerland** (AHV/BVG/Pillar 3a/CHF), with reference data for:
- AHV pensions (max rents, contribution years, early/late retirement)
- BVG mechanics (coordination deduction, conversion rates, capital withdrawal)
- Pillar 3a (max contributions, withdrawal conditions, tax treatment)
- Real estate (affordability rules, equity requirements, typical prices)
- Tax system basics (deductions, cantonal differences)
- Budget benchmarks and conservative return assumptions

Adaptable to other countries (Germany, Austria, etc.).

## Installation

### As OpenClaw skill

Copy the `skills/SKILL.md` and `references/` directory into your OpenClaw workspace skills folder, or install via the `.skill` package.

### As ayaiay pack

```bash
ayaiay install philippfrenzel/life-planner@1.0.0
```

## Files

```
life-planner/
├── ayaiay.yaml              # Pack manifest
├── README.md
├── skills/
│   └── SKILL.md             # Main skill (dialog workflow)
└── references/
    └── swiss-finance.md     # Swiss financial reference data
```

## License

MIT
