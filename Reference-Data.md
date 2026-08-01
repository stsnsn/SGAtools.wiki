# Reference Data

The classifier uses the full 562-genome SAR11_165 alignment and tree:

- `data/classifier/msa/sar11.concatenated_trimmed.faa`;
- `data/classifier/sar11.concatenated_trimmed.faa.raxml.bestTree`;
- `data/classifier/sar11.concatenated_trimmed.faa.raxml.bestModel`;
- `data/classifier/marker_order.tsv`;
- `data/classifier/sar11.partitions.txt`;
- `data/classifier/trusted_nodes.tsv`;
- `data/classifier/reference_genomes.tsv`;
- `data/classifier/placement_neighbors.tsv`.

Runtime archives are published in the [GAtools datasets Zenodo record](https://zenodo.org/records/21726922):

- `SAR11_Orthogroups_4577.hmm.tar.gz` for mapper OG HMMs;
- `SAR11_165_marker_hmms.tar.gz` for the 165 marker HMM set;
- `fna_files.tar.gz` for fastANI reference genomes.

The 20 non-SAR11 outgroups remain in the full tree and alignment so that
placement can distinguish SAR11, Clade IV-related sequences, and non-SAR11
sequences.

Downloaded archives and extracted runtime assets are cached under:

```text
~/.cache/sga-toolkit/
```

Set `SGA_CACHE_DIR` to relocate the cache. Existing files are reused and
verified; downloads occur only when an asset is absent. To prefetch assets:

```bash
sga-db download --config config/defaults.yaml
sga-db download-marker-hmm --config config/defaults.yaml
```

The cache is ignored by Git. If no local archive is available, SGAtoolkit uses
the configured Zenodo URL.
