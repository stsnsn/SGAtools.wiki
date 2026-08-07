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

## Upgrading from 0.1.1

Version 0.1.2 changes the Python import name:

```python
import sga_tools
```

The previous `import sga_toolkit` name is not provided by 0.1.2. CLI command
names are unchanged.

The default cache moves from `~/.cache/sga-toolkit/` to
`~/.cache/sga-tools/`. Existing downloads can be reused by renaming the old
directory before running 0.1.2:

```bash
mv ~/.cache/sga-toolkit ~/.cache/sga-tools
```

Skip the move if the destination already exists. `SGA_CACHE_DIR` overrides
the default location.

## Local checkout (development only)

```bash
git clone https://github.com/stsnsn/SGAtools.git
cd SGAtools
python -m pip install -e .
```

End users should install a released package instead of using editable mode.

## Runtime database cache

Missing assets are downloaded from the
[GAtools Zenodo record](https://zenodo.org/records/21726922) and stored under:

```text
~/.cache/sga-tools/
```

Set `SGA_CACHE_DIR` to use another location, for example:

```bash
export SGA_CACHE_DIR=/scratch/$USER/sga-tools-cache
```

Use `--no-download` to require that all needed assets already exist.
