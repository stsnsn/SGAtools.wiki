# Troubleshooting

## HMMER index errors

If `hmmpress` fails because only one index file exists, remove the interrupted
work directory or rerun. SGAtoolkit now recreates incomplete indexes.

## Marker alignment length mismatch

The published HMM may have been built from a different MSA checksum. When the
Atlas marker MSA is available, SGAtoolkit uses MAFFT `--add --keeplength` to
preserve current reference columns.

## EPA-ng model errors

EPA-ng requires a parameterized RAxML-NG model file. A plain IQ-TREE model
string or `.iqtree` report is not sufficient as the runtime model file.
Generate the model with RAxML-NG on the fixed reference alignment and tree,
then install the resulting `.raxml.bestModel`.

## EPA-ng exit code -9

This may indicate memory pressure. Try `--threads 1` first and inspect the
EPA-ng log and system memory. Keep marker alignment parallelism separate from
EPA-ng threads.
