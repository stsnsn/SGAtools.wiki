# Testing

Run tests that do not require external placement tools:

```bash
pytest tests -m "not integration" -v
```

Recommended manual order:

1. Run `sga-map` with `data/test_data/AG-313-A07.faa`.
2. Run `sga-map` with `data/test_data/Uisw_090.faa`.
3. Run `sga-run` with `data/test_data/AG-422-C13.fna`.
4. Confirm EPA-ng placement and jplace output.
5. Confirm ANI, taxonomy TSV, and provenance report.

When marker recovery is below 50 percent, the planned behavior is to warn,
skip placement, and report `unresolved` with a reason in the final TSV.
