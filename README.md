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
## Docker Images

The following Docker images were created and published to Docker Hub for building the Slurm-based HPC cluster:

- sakshisrushti11/controller → Slurm controller node   
- sakshisrushti11/compute → Compute node image  

These images simulate a multi-node HPC environment where the controller manages job scheduling and compute nodes execute workloads.

Each container is manually configured to participate in the Slurm cluster, enabling testing of job submission, queue management, and parallel execution.


## Slurm Commands Used

```bash
sbatch   # Submit batch jobs
srun     # Run parallel jobs
squeue   # View job queue
sinfo    # View node status
scancel  # Cancel jobs

---



