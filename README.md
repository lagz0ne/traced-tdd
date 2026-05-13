# Traced TDD

> **Every failure traces to one layer.** Tests follow the dependency graph. Each layer owns a typed error contract. Trust compounds upward. Ripples stop where you Resolve.

A Claude Code skill that turns the test suite into a diagnostic instrument: when production fails, the error type at the top boundary names the layer where handling broke.

## Install

```bash
/plugin marketplace add lagz0ne/traced-tdd
/plugin install traced-tdd@traced-tdd-marketplace
```

## What it does

Before writing tests, Claude follows this workflow:

1. Draw the layer graph (it's also the test ownership graph).
2. Declare a typed error set per layer.
3. Build an acknowledgment table — for each error, decide **Resolve**, **Transform**, or **Propagate**.
4. Place one test per acknowledgment in its owning layer.
5. Verify mechanically.

See [`SKILL.md`](skills/traced-tdd/SKILL.md) for the six rules and diagnostic checklist, and [`golden-example.md`](skills/traced-tdd/references/golden-example.md) for a worked example on a five-layer registration flow.

## License

[MIT](LICENSE)
