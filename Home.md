# SGAtoolkit

SGAtoolkit annotates SAR11 Genome Atlas orthologous groups and classifies SAR11
genomes using SAR11_165 phylogenetic placement and conservative ANI-based
species assignment.

## Main commands

```bash
sga-mapper proteins.faa --output-dir results/mapper --threads 4
sga-classify proteins.faa --onlyalign --output-dir results/alignment --threads 4
sga-classify genome.fna --output-dir results/classifier --threads 1
sga-run genome.fna --output-dir results/sample --threads 1
```

`sga-mapper` is the FAA-to-OG table workflow. `sga-classify --onlyalign` is
the FNA/FAA-to-alignment workflow. Full `sga-classify` performs placement,
trusted-node assignment, nearest-genome ANI, and conservative species
assignment. `sga-run` combines Prodigal, mapper, and classifier.

## Documentation

- [Installation](Installation)
- [Command Reference](Commands)
- [Pipeline](Pipeline)
- [Reference Data](Reference-Data)

The repository documentation is the source of truth during development:
`docs/SGAtoolkit_design.md`.
