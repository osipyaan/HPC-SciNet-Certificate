### HPC-SciNet-Certificate

## HPC205 (Mastering HPC) by Jaime Pinto

Scaling up requires:
- initial test using OOD or the appropriate login node -> small validation (1–4 CPU cores or 1 GPU) -> scale within a node -> multi-node scaling (if supported) -> production runs

# OpenMP
- multi-node scaling

# Util commands
<img width="837" height="241" alt="image" src="https://github.com/user-attachments/assets/375cedb7-1516-475b-8d58-a8a12b96900f" />

htop / jobperf - quantify CPU utilization
free / jobperf - host memory
nvidia-smi - GPU utilization and VRAM

# Error debug basics

#SBATCH --output=%x_%j.out <--- output log
#SBATCH --error=%x_%j.err <--- error log

Common error codes:
137 (out of memory)

# Integrated performance analysis tools - MAP
- To assess efficiency in our HPC use, we can utilize MAP

# DDT (Distributed Debugging Tool)
- debugging parallel, multi-threaded, and distributed applications
- supports multiple languages (ex. C++, Fortran)

# On LLMs in HPC:
https://chatbot.scinet.utoronto.ca/ - HPC Support Assistant 
- has access to user's storage quotas

# Ideas on optimizing my own HPC use:
- Record runtime and resource usage before scaling
- Efficient checkpointing (?)
- Run calculations prior on whether higher GPU requests justify increased usage time-costs wise

# Cases
192 independent serial tasks for an exclusive 192-core node - pack them via GNU Parallel

# Slurm layout vs execution model
# how many processes start (nodes × tasks per node), how many cores each process gets (cpus-per-task), and whether they span nodes

<img width="613" height="320" alt="image" src="https://github.com/user-attachments/assets/a3a396bb-3fad-449f-988e-1bfe223e594d" />

On Trillium, Slurm memory requests (such as --mem or --mem-per-cpu) are ignored, and host RAM is automatically assigned in fixed proportions based on the number of GPUs you request

