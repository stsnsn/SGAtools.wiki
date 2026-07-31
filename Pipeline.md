# Pipeline

## Integrated workflow

```text
genome.fna
  -> Prodigal
  -> SGAmapper
  -> SAR11_165 marker extraction
  -> per-marker MAFFT alignment
  -> concatenation and trim mask
  -> EPA-ng placement on full tree with outgroups
  -> trusted node assignment
  -> nearest 20 genomes
  -> fastANI
  -> TSV output
```

## Classification status

- `SAR11`: trusted family assignment;
- `SAR11-related (Clade IV)`: Clade IV placement without family assignment;
- `not SAR11`: sufficient marker recovery but outside trusted SAR11 regions;
- `unresolved`: insufficient marker recovery.

Species assignment is promoted only when ANI is at least 95 percent and the
result is compatible with placement genus.

## Progress output

Progress is written to stderr. Detailed external command output is stored in
step-specific log files under the work directory.
