# Self-Hosted Storage Server (Dual Xeon, Tailscale, MOE LLM)
ONGOING AS AT 2026-12-05

## Primary Objective
 A self-hosted storage/Local LLM hosting server built on a dual-Xeon 2U machine. It is reachable only over Tailscale (no public ports),  with plans to implement RAID5 for drive redundancy, and to expand GPU VRAM capacity to support larger Mixture-of-Expert and dense models.



## Highlights

- Currently 2tb drive capacity total with plans to acquire more hard drives to implement RAID
- Utilizing latest Ubuntu release with docker containerization
- Ran Mixture-of-Expert models across large RAM pool (gpt oss).
- [Power draw: ~100W idle, ~290 W under load]

## Hardware

| Part | Details |
|---|---|
| Server | Datto 2U |
| CPU | 2x Intel Xeon Gold 5218 |
| RAM | 8x 16 GB DDR4 ECC RDIMM (4 per CPU), running at [2666] MT/s |
| Boot drive | 1tb NVME SSD |
| Storage drives | 1 TB SATA HDD |
| Power Supply Unit | 2x 800w redundant psu 80+ platinum |
| GPU | Zotac GTX 1650 4 GB low profile  |
| Network | supports up to 10GBe ethernet |

## Design decisions

| Decision | Choice | Why |
|---|---|---|
| RAID level | single drive ext4 | expanding to RAID later |
| Software | ext4 file system | easiest for the initial one hard drive setup |
| File service | Samba | Native OS file sharing with zero web overhead |
| Remote access | Tailscale only | No public ports exposed, required for samba|
| LLM Model | gpt oss 120b | can fit model in ram with lots of extra space for the storage setup and operating system |
| GPU | gtx 1650 low profile | already had it, low profile fits directly in slot without riser or other configurations, no need for extra pcie power connections (plans for expansion) |

## Setup


### 1. Physical assembly
- Physically assembling the server
- Checking for any apparent issues with the server physically

### 2. OS and secure access
- OS: Ubuntu Server 26.10
- Static IP setup
- Tailscale Setup for encrypted WireGuard tunnel with no exposed public ports

### 3. Storage array
- Formatted storage drive with ext4
- Configured Samba
- Usable capacity 1tb nvme (for OS and LLM) and 1tb hard drive for bulk storage

### 4. LLM setup
- Installed llama.cpp
- Downloaded gpt oss 120b model
- set up model to run across cpus with system ram while offloading attention layers to the GTX 1650 4gb vram while keeping the MoE experts in ram.

### 4. Access the server from my laptop
- For access files through samba: open file manager on my laptop and connect to the server Tailscale IP, login with linux credentials, and access files (add, delete, move etc)
- For Intereacting with the LLm: open a web browser and navigate to the servers tailscale IP on the designated port.


## Limitations and next steps

**Limitations:**
- MoE model is an outdated open source model (doesn't keep up with latest model performance)
- MoE model is slow due to small vram pool and bandwith bottleneck between cpu and system ram
- No UPS setup for power outages 
- Single network provider
- No drive redundancy setup yet

**ONGOING STEPS:**
- ACQUIRING HARD DRIVES
- SETUP RAID FOR REDUNDANCY
- ACQUIRE HIGHER VRAM GPU FOR LLM MODEL
- RUN ADDIONAL TESTING AND OBTAIN MORE DOCUMENTATION
