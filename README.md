### HPC-SciNet-Certificate

## HPC205 (Mastering HPC) by Jaime Pinto
Scaling up requires:
- initial test using OOD or the appropriate login node -> small validation (1–4 CPU cores or 1 GPU) -> scale within a node -> multi-node scaling (if supported) -> production runs

# OpenMP
- multi-node scaling
- 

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

Ideas on optimizing my own HPC use:
- 
