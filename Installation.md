# Installation

## Runtime environment

Create the conda environment:

```bash
conda env create -f environment.yml
conda activate sga-toolkit
```

Runtime tools include Prodigal, HMMER, MAFFT, EPA-ng, pplacer, and fastANI.
RAxML-NG is not required by end users. It is used once by the DB builder to
create the EPA-ng model file.

## Local checkout

```bash
git clone https://github.com/stsnsn/SAR11_Atlas.git
cd SGAtoolkit
pip install -e .
```

Large HMM archives and reference genome FASTAs are resolved locally or
downloaded at runtime. They are not included in the conda package.
