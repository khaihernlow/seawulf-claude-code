# NVwulf (SBU's GPU cluster)

Checked on the cluster on 2026-11-20 (`login1`, Slurm 23.02) unless marked "docs". Re-check with `sinfo`,
`scontrol show partition <queue>` and `sacctmgr show assoc user=$USER`. NVwulf changes as SeaWulf does.

NVwulf is a separate cluster for GPU and AI work, with its own login, home, storage, Slurm accounts and quota.

## Access and connecting

- **Accounts (docs):** students and staff join an existing project, and **a SeaWulf project counts**. Open a ticket at iacs.supportsystem.com with the help topic "Request an Account for NVwulf", giving NetID, PI and project number. New projects are faculty-only (a one-page PDF to a review committee). The Slurm account name differs from SeaWulf's (here `pn_..._n` vs `pn_..._s`).
- **Login:** `ssh <netid>@login.nvwulf.stonybrook.edu`. Duo applies per connection, as on SeaWulf, so the same ways to connect work, including `scripts/sw` with `SW_HOST=nvwulf` and a separate `SW_STATE` (verified). Browser: nvwulf-ood.nvwulf.stonybrook.edu (docs).
- **Separate home:** copy your ssh public key there too. Pull data from SeaWulf by running `rsync` on NVwulf.
- **Login node:** the same per-user cap as SeaWulf, 3 CPUs and 15 GB.

## Storage and the quota that blocks jobs

| Path | Notes |
| --- | --- |
| `/lustre/nvwulf/home/<netid>` | Home |
| `/lustre/nvwulf/scratch/<netid>` | Scratch |
| `/lustre/nvwulf/projects/<group>` | Group project space |
| `/lustre/nvwulf/software` | System software |

- **One 20 GB user quota covers everything you own on `/lustre`: home, scratch, and your files in project space.** Lustre counts a file against its owner's user quota wherever it is, so weights you download into project space count too (on 2026-12-05 `lfs quota -u` showed 2.204T used of 20G, almost all of it model weights in project space). Project space also has a group quota (`lfs quota -h -g <Group>-nvwulf /lustre`, 5 TB for one group). There are no separate project quotas on home or scratch (`lfs project -d` shows 0), so moving files between them doesn't free quota. Check with **`lfs quota -h -u $USER /lustre`**; there is no `myquota` on NVwulf. A `*` after "used" means over quota.
- **Over quota means jobs stop running.** The account is switched to a QOS named `reducequotablock-qos` (max running jobs 0), and every job waits with reason **`QOSMaxJobsPerUserLimit`**. `sbatch --test-only` does *not* catch this, so it looks fine. Seen on 2026-11-20 with 27.4 GB used of 20 GB. Check `sacctmgr -n -P show assoc user=$USER format=Account,QOS`; a `reducequotablock` QOS means delete files to get under quota (or ask RCI). If jobs pend with `QOSMaxJobsPerUserLimit` while you have nothing running, check the quota first. Getting back under quota doesn't lift the block immediately: on 2026-11-20 the QOS was still in place minutes after usage dropped below 20 GB. Expect to wait for it to clear, or open a ticket asking RCI to lift it. Leave headroom too: a few hundred MB under the limit is one download away from being blocked again.
- Keep big datasets and model weights in project space, not home or scratch, but know that this does not get them out of your user quota (above). Writes were not refused past 20 GB, and on 2026-12-05 the account was still on QOS `normal` at 2.2 TB, but whether RCI's block applies to files in project space is unconfirmed: ask RCI before downloading more than 20 GB, and check `sacctmgr` (above) if jobs stop starting. Project folders are per research group (`/lustre/nvwulf/projects/<Group>-nvwulf`); check `id -Gn` for membership. Without one, the PI requests project space; a model's weights alone can exceed 20 GB.
- `/lustre/nvwulf/datahub` holds shared datasets (on 2026-11-20 only AlphaFold databases); there was no shared cache of LLM weights.

## Queues

| Queue | GPUs per node | Nodes | Max time | Max nodes/job | Per user (running / queued) | Default per GPU |
| --- | --- | --- | --- | --- | --- | --- |
| `debug-b40x4` | 4 × RTX PRO 6000 Blackwell (96 GB) | 12 | 2 h | 1 | 1 / 100 | 1 CPU, 7.9 GB |
| `b40x4` | same | 12 | 8 h | 2 | 3 / 100 | 1 CPU, 7.9 GB |
| `b40x4-long` | same | 12 | 2 days | 1 | 2 / 100 | 1 CPU, 11 GB |
| `debug-h200x4` | 4 × H200 (141 GB) | 4 | 2 h | 1 | 1 / 100 | 1 CPU, 11 GB |
| `h200x4` / `h200x4-long` | same | 4 | 8 h / 2 days | 2 / 1 | 3 / 100, 2 / 100 | 1 CPU, 11 GB |
| `h200x8` / `h200x8-long` | 8 × H200 | 4 | 8 h / 2 days | 1 | 2 / **2**, 1 / **2** | 1 CPU, 23 GB |

- Nodes have 64 cores, of which 62 are usable for jobs. Blackwell nodes have ~512 GB of RAM; H200x4 ~770 GB; H200x8 ~1.4 TB.
- The docs list a 1 h limit for the debug queues; `scontrol` shows **2 h**, and debug jobs get a big priority boost (PriorityJobFactor 1000).
- **The default is 1 CPU per GPU.** Ask explicitly for CPUs (`-c` or `--cpus-per-gpu`) and `--mem` sized to the work; data loading needs more than one core.
- **Fair-share cost:** usage is billed at 100 per H200 GPU, 50 per Blackwell GPU and 1 per CPU. A Blackwell GPU uses up your priority half as fast, so use it unless you need H200 memory or speed.
- Priority queues (`p-…`) need a dedicated allocation.
- **Load on 2026-11-20 evening:** H200 queues were heavily oversubscribed (h200x4: 3 running, 108 waiting). Blackwell was moderate (b40x4: 7 running, 28 waiting), and the debug queues were empty. Check before choosing: `squeue -h -p <queue> -t PD | wc -l`.
- GPUs are requested with `--gres=gpu:N`; the GPU type is set by the queue.

## Idle GPUs are flagged: run CPU-only work with no GPU

- **Every NVwulf queue is a GPU queue** (`sinfo -s`, 2026-12-05): b40x4, h200x4 and h200x8, each with debug and `-long` variants. **But the b40 queues take jobs that ask for no GPU** (RCI, ticket #163988, 2026-12-08): leave out `--gres`/`--gpus` and submit to `b40x4` (8 h) or `b40x4-long` (2 days). Verified 2026-12-08: such a job started at once on a b40x4 node with no GPU (`CUDA_VISIBLE_DEVICES` empty, billed 1 per CPU) and reached huggingface.co.
- **RCI monitors GPU use.** A job whose GPUs average under 20% over six samples in an hour gets an email to the user (cc `hpc_admins`) naming the job, node and GPU, and the email says under-use of past and running jobs **lowers the priority of new jobs**. Seen 2026-12-05: one email per download job, each sent about an hour after the job started.
- So **never ask for a GPU for CPU-only work**: downloads, unpacking, preprocessing and post-processing all leave it at 0%. Two ways RCI approves (ticket #163988):
  - **A zero-GPU job on `b40x4`** (above). Best for anything big or long, and a GPU job can wait on it with `--dependency=afterok:<id>`.
  - **The login node, in `tmux`** (3 CPUs, 15 GB; RCI says it's fine for downloads, and faster than a job): `tmux new -s hf_download`, run the download, detach with Ctrl+b then d, and `tmux attach -t hf_download` later. Log back into the same login node to reattach. Claude can't use `tmux` interactively through `sw`; the non-interactive equivalent is `setsid nohup nice -n 10 <cmd> > log 2>&1 < /dev/null &`. On 2026-12-05, finishing an interrupted download of an ~860 GB model this way worked.
- Fold short CPU steps into the GPU job itself rather than submitting them separately.
- **Cap each download attempt** (`timeout 1h ...` in a retry loop). A Hugging Face download stalled on its last file for 4.5 hours with no error and no progress until the job's time limit (2026-12-05); a fresh attempt finished it in seconds. Finished files stay in the cache, so a retry resumes.
- For a whole-node job that idles while the model loads, a few minutes is fine; the email needs an hour under 20%.

## Software

- Environment Modules 4.5, as on SeaWulf, but a different set. Notable:
  - **ready-made `pytorch/2.7.1` and `2.9.1`, `tensorflow/2.19.0`, `vllm/0.11.2` and `0.13.0`**;
  - `cuda12.8`, `nccl`, gcc 11 to 15, openmpi;
  - `claude-code/latest`.
- The ready-made modules work (imports tested on the login node, 2026-11-20): `vllm/0.13.0` brings Python 3.11 and torch 2.9.0 (CUDA 12.8); `pytorch/2.9.1` brings Python 3.14 and torch 2.9.1 (CUDA 13.0). For vLLM or PyTorch work, `module load` is often enough: no env to build, and nothing against the 20 GB quota. `module purge` prints a harmless "Unloading shared" warning.
- `singularity` (SingularityCE 4.5.1); no `apptainer`.
- The login node reaches GitHub, Hugging Face and PyPI.
- Rebuild compiled code on NVwulf rather than reusing SeaWulf builds.

## A first GPU job

```
#!/bin/bash
#SBATCH --job-name=gpu-test
#SBATCH --partition=debug-b40x4        # empty, high priority, 2 h; move to b40x4 / h200x4 for real runs
#SBATCH --gres=gpu:1
#SBATCH --cpus-per-task=8              # the default is 1 CPU per GPU
#SBATCH --mem=64G
#SBATCH --time=00:30:00
#SBATCH --output=%x-%j.out
set -euo pipefail
module load pytorch/2.9.1              # or your own env
nvidia-smi
python -c "import torch; print(torch.cuda.get_device_name(0))"
```
