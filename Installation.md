# Installation

## Conda installation (recommended)

SGAtools is published as `sar11-genome-atlas-tools` on the `stsnsn`
Anaconda.org channel. Bioconda and conda-forge supply its dependencies.

```bash
conda create -n sga-tools \
  -c stsnsn \
  -c conda-forge \
  -c bioconda \
  --strict-channel-priority \
  sar11-genome-atlas-tools
conda activate sga-tools
```

Verify the installation:

```bash
sga-db --version
sga-mapper --version
sga-classify --version
sga-run --version
```

## PyPI installation

The Python package is also available from PyPI:

```bash
python -m pip install sar11-genome-atlas-tools
```

PyPI does not install Prodigal, HMMER, EPA-ng, fastANI, MAFFT, or FastTree.
Those native executables must be installed separately and available on
`PATH`.

## Runtime database cache

Missing assets are downloaded from the
[SGAtools Zenodo record](https://zenodo.org/records/21726922) and stored under:

```text
~/.cache/sga-tools/
```

Set `SGA_CACHE_DIR` to use another location, for example:

```bash
export SGA_CACHE_DIR=/scratch/$USER/sga-tools-cache
```

Use `--no-download` to require that all needed assets already exist.

See [Example Tests](Example-Tests) for reproducible commands using the public
FAA and FNA files in the GitHub repository.
