# Pipeline

## Component workflows

```text
proteins.faa
  -> sga-mapper
  -> sga_mapper.tsv

FNA or FAA
  -> sga-classify --onlyalign
  -> alignment.faa

genome.fna (+ optional proteins.faa)
  -> marker extraction
  -> per-marker MAFFT --add --keeplength
  -> concatenation and trim mask
  -> EPA-ng or pplacer placement
  -> trusted family/genus/subclade assignment
  -> nearest 20 references
  -> fastANI
  -> marker summary + classification TSV
```

## Integrated workflow

```text
genome.fna
  -> Prodigal
  -> sga-mapper
  -> sga-classify
  -> mapper table + classification table + reports
```

## Batch workflow

Directory input is processed stage-by-stage:

```text
FAA files -> collision-safe combined FAA -> one HMM search
marker queries from all samples -> one MAFFT call per marker
per-sample concatenation/trimming -> one multi-query EPA-ng/pplacer call
placements -> group identical neighbor sets -> grouped fastANI calls
results -> aggregate TSV + per-sample output directories
```

For FNA directories, independent Prodigal jobs run concurrently. `--threads`
is the total concurrency budget: MAFFT and EPA-ng receive that count, while
concurrent Prodigal and fastANI work is divided at the process level.

The active placement reference is `full_with_outgroup`: 542 SAR11 genomes and
20 outgroup genomes. A placement in a trusted SAR11 family region is reported
as `SAR11`. A placement in configured family-unassigned Clade IV edges is
reported as `SAR11-related (Clade IV)`. An edge containing only outgroup
descendants is `not_SAR11`; a SAR11/outgroup mixed edge is `unresolved`.
Below 50% marker recovery is also `unresolved`, and placement is skipped.
ANI is skipped for outgroup and mixed-boundary placements.

Species assignment is promoted only when ANI is at least 95%, the aligned
fraction passes the configured threshold, and the result does not conflict with
the placement genus.

## Alignment details

The classifier extracts the SAR11_165 marker set, selects one protein per
marker, and adds each query to the published marker alignment while preserving
the reference columns. The 165 marker blocks are concatenated in the order in
`marker_order.tsv`, then the zero-based trim mask is applied. The final query
has the same 44,148 columns as the trimmed reference alignment.

The classifier uses the RAxML-NG-evaluated fixed-tree artifacts:

```text
sar11.concatenated_trimmed.faa.raxml.bestTree
sar11.concatenated_trimmed.faa.raxml.bestModel
```

The model is `VT+F+I+R10`, matching the ModelFinder result used for the
reference tree. RAxML-NG is a DB-builder dependency, not an end-user runtime
dependency.

## Progress and logs

Progress is written to stderr. Interactive terminals show Rich spinners for
external commands and a determinate bar for marker-wise MAFFT. Noninteractive
execution falls back to compact stderr messages. Each external command keeps a
step log under the output work directory. `sga-run` assembles these logs into
`run.log` is assembled only after the complete workflow succeeds, then the
individual step logs are removed. Failed runs retain individual logs for
diagnosis.

Full EPA-ng placement warns when detected physical memory is below 128 GiB.
This is a warning based on the current full reference benchmark and does not
automatically stop the run.
