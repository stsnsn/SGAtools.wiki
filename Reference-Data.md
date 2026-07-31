# Reference Data

The classifier uses the full 562-genome SAR11_165 alignment and tree:

- `data/classifier/msa/sar11.concatenated_trimmed.faa`;
- `data/classifier/SAR11_542_SCG165_iqtree.tree`;
- `data/classifier/sar11.concatenated_trimmed.faa.raxml.bestModel`;
- `data/classifier/marker_order.tsv`;
- `data/classifier/sar11.partitions.txt`;
- `data/classifier/trusted_nodes.tsv`;
- `data/classifier/reference_genomes.tsv`;
- `data/classifier/placement_neighbors.tsv`.

The 20 non-SAR11 outgroups remain in the full tree and alignment so that
placement can distinguish SAR11, Clade IV-related sequences, and non-SAR11
sequences.

Reference genome FASTAs are cached under:

```text
data/mapper/reference_genomes/
```

The cache is ignored by Git. If no local archive is available, SGAtoolkit uses
the configured Zenodo URL.
