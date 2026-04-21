# SDN-Bandwidth-Mininet
Orange-level-Assignment
# Bandwidth Measurement and Analysis using Software Defined Networking (SDN) in Mininet

---

## Problem Statement

Traditional networks are difficult to test and reconfigure without physical hardware. This project uses **Software Defined Networking (SDN)** and the **Mininet network emulator** to measure and compare **TCP bandwidth performance** across three different virtual network topologies.

The goal is to understand how topology structure affects network throughput, using the **iperf** tool to benchmark bandwidth between hosts under each configuration.

---

## Topologies Implemented

| # | Topology | Command | Hosts | Switches |
|---|----------|---------|-------|----------|
| 1 | Linear (4 hosts) | `sudo mn --topo linear,4 --controller=default` | h1 h2 h3 h4 | s1 s2 s3 s4 |
| 2 | Tree (depth=2, fanout=2) | `sudo mn --topo tree,depth=2,fanout=2 --controller=default` | h1 h2 h3 h4 | s1 s2 s3 |
| 3 | Single Switch (4 hosts) | `sudo mn --topo single,4 --controller=default` | h1 h2 h3 h4 | s1 |

---

## Setup Steps

### Prerequisites

- Ubuntu Linux (18.04 / 20.04 / 22.04)
- Python 3.x
- Mininet
- iperf

### 1. Install Mininet

```bash
sudo apt-get update
sudo apt-get install mininet -y
```

### 2. Verify Mininet Installation

```bash
sudo mn --test pingall
```

### 3. Install iperf (if not already installed)

```bash
sudo apt-get install iperf -y
```

### 4. Run Each Topology

**Linear Topology:**
```bash
sudo mn --topo linear,4 --controller=default
```

**Tree Topology:**
```bash
sudo mn --topo tree,depth=2,fanout=2 --controller=default
```

**Single Switch Topology:**
```bash
sudo mn --topo single,4 --controller=default
```

### 5. Inside the Mininet CLI — Test Connectivity

```bash
mininet> pingall
```

### 6. Inside the Mininet CLI — Measure Bandwidth

```bash
mininet> iperf
```

### 7. Exit Mininet

```bash
mininet> exit
```

---

## Expected Output

### Connectivity Test (pingall)

```
*** Ping: testing ping reachability
h1 -> h2 h3 h4
h2 -> h1 h3 h4
h3 -> h1 h2 h4
h4 -> h1 h2 h3
*** Results: 0% dropped (12/12 received)
```

All hosts can communicate — 0% packet loss confirmed.

### Bandwidth Test (iperf)

```
*** Iperf: testing TCP bandwidth between h1 and h4
*** Results: ['XX.X Gbits/sec', 'XX.X Gbits/sec']
```

| Topology | Bandwidth (Gbits/sec) |
|----------|-----------------------|
| Single Switch | ~27.1 Gbits/sec |
| Linear | ~24.8 – 24.9 Gbits/sec |
| Tree (depth=2, fanout=2) | ~22.9 – 23.0 Gbits/sec |

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Mininet | Network emulation |
| iperf | TCP bandwidth measurement |
| OpenFlow (default controller) | SDN control plane |
| Ubuntu Linux | Host operating system |

---

## Key Observations

- 0% packet loss was observed in all three topologies, confirming correct SDN controller behaviour.
- The Single Switch topology achieved the highest throughput (~27.1 Gbits/sec) due to single-hop communication.
- The Linear topology showed slightly lower bandwidth (~24.8 Gbits/sec) due to multi-hop forwarding between h1 and h4.
- The Tree topology recorded ~22.9–23.0 Gbits/sec, with marginal overhead from hierarchical switching.

---

## Conclusion

SDN combined with Mininet provides a flexible, cost-effective platform for network performance testing. The iperf tool reliably measures TCP throughput across different topologies, and results confirm that topology structure directly affects bandwidth performance.

---
