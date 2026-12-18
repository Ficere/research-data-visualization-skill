# research-data-visualization-skill

Agent Skill for turning raw scientific tables (CSV/TSV/JSON/SQLite) into **publication-ready,
audit-gated figures**: data profiling → declared figure spec → deterministic statistics → SVG +
300 dpi PNG → standalone caption → independent data↔statistics↔figure↔caption audit → output
contract assembly.

- Entry point: [`SKILL.md`](SKILL.md) (YAML frontmatter `name`/`description`, rules, workflow, failure table).
- Self-check (synthetic case, stdlib only): `python3 scripts/selfcheck.py --work /tmp/viz-selfcheck`
  → `RESULT: PASS (48/48 checks)`.
- Example: [`examples/synthetic_case`](examples/synthetic_case) → [`examples/example_output`](examples/example_output).
- Only Python 3 standard library is required; figures are deterministic (identical SVG/PNG bytes on re-run).

## What it guarantees

- Every plotted number is recomputed from the raw table by `compute_stats.py`; `audit_figure.py`
  re-runs preparation and statistics and rejects tampered `stats.json`.
- Bar charts start at zero; error bars carry their definition (SD/SEM/95% CI/IQR); n is shown per
  group and stated in the caption; tests (Welch t / ANOVA / Kruskal-Wallis / Pearson / Spearman / OLS)
  are selected by rule and printed with statistic, df and p.
- Colour-blind-safe Okabe-Ito palette plus a second encoding (value labels, marker shapes, dash
  patterns) for greyscale readability; text ≥ 6 pt drawn (base ≥ 7 pt); 90×72 mm default canvas.
- Transparent cleaning rules (missing/duplicate/outlier/filter/derive) with rows-in/out reconciliation.
- `result.json` carries `case_id`, every `output_contract` field, artifacts with sha256, sources,
  uncertainty, limitations and change log.

## License

MIT (see `LICENSE`).
