# Rutgers Amarel HPC

_Guide to using the Amarel high-performance computing cluster at Rutgers._

---

## Getting Access

1. Create an account at [oarc.rutgers.edu/amarel](https://oarc.rutgers.edu/amarel/)
2. Request access through your PI — they must be an authorized sponsor
3. Complete the required training (check OARC website for current requirements)
4. Connect via SSH: `ssh <netid>@amarel.rutgers.edu`

---

## Basic Concepts

| Term | Meaning |
|---|---|
| Login node | Where you land after SSH — do NOT run heavy jobs here |
| Compute node | Where jobs run — submit via SLURM |
| SLURM | Job scheduler used on Amarel |
| Partition | Queue type (e.g., `main`, `gpu`, `mem`) |
| Module | Software environment loaded with `module load` |

---

## Submitting a Job (SLURM)

Basic SLURM batch script template:

```bash
#!/bin/bash
#SBATCH --job-name=my-job
#SBATCH --output=logs/my-job-%j.out
#SBATCH --error=logs/my-job-%j.err
#SBATCH --time=04:00:00          # Max runtime (HH:MM:SS)
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --partition=main

module purge
module load R/4.3.1              # or python/3.11.4 etc.

Rscript my_analysis.R
```

Submit with: `sbatch my_script.sh`

---

## Useful SLURM Commands

```bash
sbatch script.sh        # Submit a job
squeue -u $USER         # Check your jobs
scancel <jobid>         # Cancel a job
sinfo                   # Check partition availability
sacct -j <jobid>        # Job accounting info
```

---

## Storage on Amarel

| Location | Path | Use |
|---|---|---|
| Home directory | `/home/<netid>/` | Small scripts, configs (50GB limit) |
| Scratch | `/scratch/<netid>/` | Large data, temp files — NOT backed up |
| Project storage | _TBD — ask PI_ | Shared project data |

> ⚠️ Scratch is not backed up. Copy important outputs to project storage or your local machine.

---

## Loading Software

```bash
module avail              # List available software
module load R/4.3.1       # Load R
module load python/3.11.4 # Load Python
module list               # See what's loaded
module purge              # Clear all modules
```

---

## Running R on Amarel

> 📝 **To fill in:** Notes on using `renv` on Amarel, installing packages to a personal library, parallel computing in R (`foreach`, `future`).

---

## Running Python on Amarel

> 📝 **To fill in:** Setting up conda environments on Amarel, activating in SLURM scripts.

---

## Resources

- [Amarel User Guide](https://sites.google.com/view/cluster-user-guide)
- [OARC Office Hours](https://oarc.rutgers.edu/) — _TBD: schedule and link_
- [SLURM documentation](https://slurm.schedmd.com/)
