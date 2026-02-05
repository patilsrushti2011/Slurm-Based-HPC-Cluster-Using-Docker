# Slurm-Based-HPC-Cluster-Using-Docker
Slurm-based HPC cluster built using Docker containers to simulate controller and compute nodes with job scheduling and parallel execution.

# Slurm-Based HPC Cluster Using Docker

## Overview

This project demonstrates the creation of a High Performance Computing (HPC) cluster using Docker containers and Slurm workload manager. A virtual cluster environment was built by manually configuring a Slurm controller node and multiple compute nodes inside Docker containers.

The setup simulates a real HPC cluster and allows testing of job scheduling, queue management, and parallel execution without physical hardware.

---

## Objectives

- Build an HPC cluster using Docker containers  
- Configure Slurm controller and compute nodes manually  
- Test job submission and scheduling  
- Execute parallel workloads using Slurm commands  
- Understand core HPC concepts in a practical environment  

---

## Architecture

- One Slurm Controller Node  
- Multiple Slurm Compute Nodes (Docker containers)  
- Shared network between containers  
- Slurm workload manager for job scheduling  

---

## Technologies Used

- Docker  
- Slurm  
- Linux  
- Shell Scripting  

---

## Features

- Multi-node cluster simulation using Docker  
- Manual Slurm configuration (slurm.conf)  
- Job submission using `sbatch`  
- Interactive job execution using `srun`  
- Queue monitoring using `squeue`  
- Parallel task execution across compute nodes  

---

## Slurm Commands Used

```bash
sbatch   # Submit batch jobs
srun     # Run parallel jobs
squeue   # View job queue
sinfo    # View node status
scancel  # Cancel jobs

