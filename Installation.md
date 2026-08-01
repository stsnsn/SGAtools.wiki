# Installation

## Runtime environment

For the released package, create the conda environment:

```bash
conda create -n sga-toolkit -c conda-forge -c bioconda \
  sar11-genome-atlas-tools
conda activate sga-toolkit
```

Runtime tools include Prodigal, HMMER, MAFFT, EPA-ng, and fastANI.
RAxML-NG is not required by end users. It is used once by the DB builder to
create the EPA-ng model file.

## Local checkout (development only)

```bash
git clone https://github.com/stsnsn/SGAtoolkit.git
cd SGAtoolkit
pip install -e .
```

For a released conda package, use `conda install` instead; end users do not
need `pip install -e .`.

## Runtime database cache

The first command that needs a missing database asset downloads it from the
GAtools Zenodo record. Downloaded archives and extracted profiles are stored
under:

```text
~/.cache/sga-toolkit/
```

Set `SGA_CACHE_DIR` to move this cache, for example on a shared server:

```bash
export SGA_CACHE_DIR=/scratch/$USER/sga-toolkit-cache
```

The OG HMM archive, SAR11_165 marker HMM archive, and reference genome archive
are reused on later runs. Use `--no-download` to require that all required
assets already exist and fail instead of downloading.
