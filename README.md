# SDN Firewall using Mininet and Ryu Controller

## Problem Statement

This project implements an SDN-based stateless firewall using Mininet and the Ryu OpenFlow controller. The firewall selectively blocks or allows traffic between hosts in the network based on predefined flow rules installed on the switch. It demonstrates controller-switch interaction, match-action flow rule design, and observable network behavior using OpenFlow 1.3.

**Firewall Policy:**
- h1 ↔ h2 : ALLOWED
- h1 ↔ h3 : ALLOWED
- h2 ↔ h3 : BLOCKED (in both directions)

---

## Network Topology

```
h1 (10.0.0.1) ──┐
h2 (10.0.0.2) ──┤── s1 (OVS Switch) ── Ryu Controller
h3 (10.0.0.3) ──┘
```

---

## Setup & Execution

### Prerequisites
- Ubuntu 22.04 (tested on UTM on Apple Silicon)
- Mininet installed
- Python 3.9
- Ryu controller (installed in virtual environment)

### Installation

**1. Install Mininet:**
```bash
sudo apt-get update
sudo apt-get install mininet
git clone https://github.com/mininet/mininet
cd mininet
sudo util/install.sh -a
```

**2. Set up Ryu in a virtual environment:**
```bash
sudo apt install python3.9 python3.9-venv -y
python3.9 -m venv ~/ryu-env
source ~/ryu-env/bin/activate
pip install setuptools==58.0.0
pip install ryu eventlet==0.30.2
```

### Running the Project

**Terminal 1 — Start Ryu Controller:**
```bash
source ~/ryu-env/bin/activate
cd ~/sdn-project
ryu-manager firewall.py
```

**Terminal 2 — Start Mininet:**
```bash
cd ~/sdn-project
sudo mn --custom topology.py --topo sdntopo --controller=remote --switch ovsk,protocols=OpenFlow13
```

---

## Project Structure

```
sdn-project/
├── firewall.py       # Ryu controller with firewall logic
├── topology.py       # Custom Mininet topology
└── README.md
```

---

## Expected Output

### Controller (Terminal 1):
```
Switch 1 connected
BLOCK rule installed: 10.0.0.2 -> 10.0.0.3
BLOCK rule installed: 10.0.0.3 -> 10.0.0.2
ALLOWED packet: 10.0.0.1 -> 10.0.0.2
ALLOWED packet: 10.0.0.1 -> 10.0.0.3
```

### Flow Table (run inside Mininet CLI):
```
sh ovs-ofctl -O OpenFlow13 dump-flows s1
```
Expected entries:
- priority=100, drop rules for h2↔h3
- priority=10, forward rules for allowed pairs
- priority=0, table-miss rule to controller

---

## Test Scenarios

### Scenario 1: Allowed Traffic (h1 ↔ h2 and h1 ↔ h3)

```bash
mininet> h1 ping -c 3 h2
mininet> h1 ping -c 3 h3
```

**Expected:** 0% packet loss

```bash
mininet> h2 iperf -s &
mininet> h1 iperf -c 10.0.0.2
```

**Expected:** Successful TCP connection, high bandwidth

---

### Scenario 2: Blocked Traffic (h2 ↔ h3)

```bash
mininet> h2 ping -c 3 h3
mininet> h3 ping -c 3 h2
```

**Expected:** 100% packet loss

```bash
mininet> h3 iperf -s &
mininet> h2 iperf -c 10.0.0.3 -t 5
```

**Expected:** Connection hangs/times out — TCP blocked by firewall

---

## Proof of Execution

### Screenshot 1 — Flow Table
![Flow Table](screenshots/flow_table.png)

### Screenshot 2 — Allowed Ping (h1 → h2)
![Allowed Ping](screenshots/allowed_ping.png)

### Screenshot 3 — Blocked Ping (h2 → h3)
![Blocked Ping](screenshots/blocked_ping.png)

### Screenshot 4 — iperf Allowed (h1 → h2)
![iperf Allowed](screenshots/iperf_allowed.png)

### Screenshot 5 — iperf Blocked (h2 → h3)
![iperf Blocked](screenshots/iperf_blocked.png)

---

## How It Works

1. When the switch connects, the controller installs **high priority (100) DROP rules** for h2↔h3 traffic directly on the switch.
2. All other traffic hits the **table-miss rule (priority 0)** and is sent to the controller.
3. The controller logs the packet as ALLOWED and installs a **priority 10 forward rule** so future packets bypass the controller.
4. Blocked traffic never reaches the controller — it is dropped at the switch level by the pre-installed flow rules.

---

## References

- [Mininet Official Documentation](http://mininet.org)
- [Ryu SDN Controller Documentation](https://ryu.readthedocs.io)
- [OpenFlow 1.3 Specification](https://opennetworking.org/wp-content/uploads/2014/10/openflow-spec-v1.3.0.pdf)
- [Open vSwitch Documentation](https://www.openvswitch.org)
