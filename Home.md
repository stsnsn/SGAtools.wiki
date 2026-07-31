# SGAtoolkit

SGAtoolkit annotates SAR11 Genome Atlas orthologous groups and classifies
genomes by SAR11_165 phylogenetic placement.

## Main commands

```bash
sga-map proteins.faa --output annotations.tsv --threads 4
sga-classify genome.fna --proteins proteins.faa --output taxonomy.tsv --threads 1
sga-run genome.fna --output-dir results/sample --threads 1
```

## Documentation

- [Installation](Installation)
- [Pipeline](Pipeline)
- [Reference Data](Reference-Data)
- [Testing](Testing)
- [Troubleshooting](Troubleshooting)

The repository documentation is the source of truth during development:
`docs/SGAtoolkit_design.md`.
