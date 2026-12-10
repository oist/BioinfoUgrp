# Nanopore sequencing

Modules for basecalling and processing Oxford Nanopore Technologies (ONT)
data.  Basecalling needs GPUs, so it runs on Saion.  If modules are new to
you, read the [main page](../README.md) first.  The examples use the long
`module` form, which works on Saion.

```bash
module load bioinfo-ugrp-modules
module avail                 # look for Dorado, pod5, modkit, …
```

The names in the table are those given at installation; check the exact
names and the versions with `module avail`.

| Module (🏠 homepage) | Purpose |
|---|---|
| `Dorado` [🏠](https://github.com/nanoporetech/dorado "Homepage") | ONT's current basecaller; loads `Dorado-models` |
| `Dorado-models` [🏠](https://github.com/nanoporetech/dorado "Homepage") | Dorado basecalling models; sets `DORADO_MODELS` to their directory |
| `pod5` [🏠](https://pypi.org/project/pod5/ "Homepage") | Tools for the POD5 raw data format |
| `modkit` [🏠](https://github.com/nanoporetech/modkit "Homepage") | Analysis of modified bases |
| `medaka` [🏠](https://github.com/nanoporetech/medaka "Homepage") | Consensus and variant calling (old version) |
| `ont_fast5_api` [🏠](https://github.com/nanoporetech/ont_fast5_api "Homepage") | Tools for the older FAST5 format |
| `Other/vbz_compression` [🏠](https://github.com/nanoporetech/vbz_compression "Homepage") | HDF5 plugin needed to read VBZ-compressed FAST5 files; sets `HDF5_PLUGIN_PATH` |
| `Guppy` [🏠](https://community.nanoporetech.com/protocols/Guppy-protocol "Homepage") | The previous basecaller; kept only to reproduce old analyses |
| `Rerio` [🏠](https://github.com/nanoporetech/rerio "Homepage") | Research models for Guppy; sets `RERIO_MODELS` |

Dorado, Guppy and Rerio are not free software: read their licences before
use.

## Basecalling with Dorado

Dorado does not work with the P100 GPUs, so use the V100 (or A100)
partitions.  These partitions require an application to SCDA; see
[the Saion system](https://scda-guide.oist.jp/saion-system.html).  If your
account has the former `gpu` partition, which holds both P100 and V100
nodes, request a V100 with `--partition=gpu --gres=gpu:v100:1`.

```bash
module load bioinfo-ugrp-modules
module load Dorado
ls $DORADO_MODELS                                      # available models
srun -p gpu-v100 -t 0-01:00:00 dorado basecaller -h    # help
```

Basecall in a batch script submitted with `sbatch` (see
[Using modules in Slurm jobs](../README.md#using-modules-in-slurm-jobs)).
On Saion, the script must start with `#!/bin/bash -l`.

```bash
#!/bin/bash -l
#SBATCH --partition=gpu-v100
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8
#SBATCH --mem=20G
#SBATCH --time=2-00:00:00

module load bioinfo-ugrp-modules
module load Dorado
dorado basecaller --recursive $DORADO_MODELS/<model> <directory of POD5 files> > /work/YourUnitU/calls.bam
```

The output is unaligned BAM.  `--emit-fastq` gives FASTQ instead, without
modified-base calls or move tables.

### Older data: R9.4.1 flow cells and FAST5 files

Since version 1.0, Dorado reads only POD5 files and has no R9.4.1 models;
version 0.9.6 is the last one that supports both
([release notes of 1.0.0](https://github.com/nanoporetech/dorado/releases/tag/v1.0.0)).
`module avail Dorado` lists the installed versions.  The R9.4.1 models are
the `dna_r9.4.1_*` directories of `$DORADO_MODELS`; give the model as a
path, because Dorado cannot select one for FAST5 input.  Reading FAST5
files is slow; converting them first with `pod5 convert fast5` (module
`pod5`) is optional.

Dorado 0.9.6 needs a newer C library than the one on the V100 nodes, and
stops there with ``version `GLIBC_2.29' not found``.  Run it in a Debian 12
Singularity image, which provides that library.  `--nv` gives the container
the GPUs and the host's NVIDIA driver (Dorado brings its own CUDA
libraries), and `-B /bucket` makes the Dorado installation, the models and
your data visible in it.  Pull the image once, on a login node:

```bash
module load singularity
singularity pull ~/debian_bookworm.sif docker://debian:bookworm
```

Then replace the last two lines of the batch script with:

```bash
module load Dorado/0.9.6
module load singularity
singularity exec --nv -B /bucket ~/debian_bookworm.sif \
  dorado basecaller --recursive $DORADO_MODELS/dna_r9.4.1_e8_sup@v3.6 <directory of FAST5 files> > /work/YourUnitU/calls.bam
```

## Guppy and Rerio (legacy)

Guppy was ONT's basecaller before Dorado and will not be updated.  We keep
the old versions so that past analyses can be reproduced.  Rerio provides
research models for Guppy and sets `RERIO_MODELS`.

```bash
module load bioinfo-ugrp-modules
module load Guppy Rerio
srun -p gpu-v100 --gres gpu:1 --mem 20G -t 2-00:00:00 \
  guppy_basecaller -i <FAST5 directory> --recursive -s <output directory> \
    -d $RERIO_MODELS -c res_dna_r941_min_crf_v031.cfg \
    --device auto --num_callers 16 --records_per_fastq 0 \
    --qscore_filtering --min_qscore 7 --calib_detect
```

Without Rerio, replace `-d … -c …` with the flow cell and kit, for instance
`--flowcell FLO-MIN106 --kit SQK-LSK109`.  For GPU acceleration, `srun` needs
`--gres gpu:1` and `guppy_basecaller` needs `--device auto`.

Installation recipes are in [dev/Nanopore.md](../dev/Nanopore.md).
