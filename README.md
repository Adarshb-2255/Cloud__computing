# Cloud Computing Laboratory

A collection of practical Cloud Computing experiments covering virtualization, container performance, Kubernetes cluster administration, resource allocation, scheduling, and service load balancing.

## Experiments

| Experiment | Topic | Main tools / technologies |
|---|---|---|
| [Experiment 1 – Virtualization Performance Analysis](Experiment-1-Virtualization-Performance/README.md) | Compare Type-1 and Type-2 hypervisors using CPU benchmarking. | Proxmox VE, VMware Workstation, Ubuntu, Sysbench |
| [Experiment 2 – Virtual Machines and Containers](Experiment-2/README.md) | Measure VM/container CPU and disk performance and run a containerized API. | VMware Workstation, Ubuntu, Docker, Sysbench, fio, FastAPI |
| [Experiment 3 – Kubernetes Cluster, Scaling and Self-Healing](Experiment-3/README.md) | Build a three-node local Kubernetes cluster, deploy NGINX, scale replicas, and observe self-healing. | Windows, PowerShell, Docker Desktop, kind, kubectl, Kubernetes, NGINX |
| [Experiment 4 – Kubernetes Resource Allocation and Load Balancing](Experiment-4/README.md) | Configure CPU/memory requests and limits, inspect Pod placement, scale workloads, and test a Service. | kind, Kubernetes, kubectl, YAML, NodePort Service, curl |

## Repository structure

```text
Cloud__computing/
├── README.md
├── Experiment-1-Virtualization-Performance/
│   ├── README.md
│   ├── Type-1-Proxmox-VE/
│   └── Type-2-VMware-Workstation/
├── Experiment-2/
│   ├── README.md
│   ├── api/
│   ├── docker/
│   ├── graphs/
│   ├── results/
│   └── screenshots/
├── Experiment-3/
│   ├── README.md
│   ├── config/
│   ├── screenshots/
│   └── scripts/
└── Experiment-4/
    ├── README.md
    ├── graphs/
    ├── k8s/
    ├── results/
    ├── screenshots/
    └── scripts/
```

## Suggested workflow

1. Start with Experiment 1 to understand hypervisors and VM performance.
2. Complete Experiment 2 to compare VM and container workloads.
3. Complete Experiment 3 to create and operate the local Kubernetes cluster.
4. Use the cluster from Experiment 3 for Experiment 4's resource scheduling and Service tests.

Each experiment folder contains its own report and supporting files such as scripts, configuration, results, graphs, or screenshots where applicable. Open the experiment-specific README for setup instructions, methodology, commands, observations, results, limitations, and references.

## Notes

- Results are specific to the hardware, software versions, and configurations recorded in each experiment report.
- Review the limitations in each report before treating a measurement as a general performance claim.
- Do not commit credentials, access tokens, private keys, or other secrets to this repository.
