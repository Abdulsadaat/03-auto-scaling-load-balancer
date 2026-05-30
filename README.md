# ⚖️ Auto Scaling Group & Application Load Balancer

> **AWS Lab Project** | EC2 · Auto Scaling · ALB · Launch Template · CloudWatch · Target Groups

---

## 📋 Project Overview

This project configures a fully automated, self-healing EC2 infrastructure using an Auto Scaling Group (ASG) paired with an Application Load Balancer (ALB). Instances launch automatically from a launch template, register with the load balancer, and scale in/out based on real CPU demand.

Completed as a timed challenge lab — no pausing, no reverting. End-to-end deployment and validation in a single session.

---

## 🏗️ Architecture Diagram

```
                    ┌──────────────────────────────────────┐
     Internet ────▶ │   Application Load Balancer (ALB)    │
                    │   Listener: Port 80                  │
                    │   Scheme: Internet-facing            │
                    └───────────────┬──────────────────────┘
                                    │
                                    ▼
                    ┌──────────────────────────────────────┐
                    │         TARGET GROUP                  │
                    │   Protocol: HTTP  Port: 80            │
                    │   Health Check: GET /health → 200     │
                    └───────────────┬──────────────────────┘
                                    │
                    ┌───────────────▼──────────────────────┐
                    │       AUTO SCALING GROUP              │
                    │                                      │
                    │   Minimum Instances:  2              │
                    │   Maximum Instances:  6              │
                    │   Desired Capacity:   2              │
                    │                                      │
                    │   Scale-OUT trigger: CPU ≥ 80% (2min)│
                    │   Scale-IN  trigger: CPU ≤ 30% (5min)│
                    │                                      │
                    │  ┌──────────┐ ┌──────────┐          │
                    │  │  EC2 #1  │ │  EC2 #2  │  (+ more)│
                    │  │  AZ: 1a  │ │  AZ: 1b  │          │
                    │  └──────────┘ └──────────┘          │
                    └──────────────────────────────────────┘
                                    │
                    ┌───────────────▼──────────────────────┐
                    │        LAUNCH TEMPLATE                │
                    │   AMI: Amazon Linux 2                 │
                    │   Type: t3.micro                      │
                    │   SG: Allow port 80 from ALB-SG only  │
                    │   User Data: Auto-installs web server  │
                    └──────────────────────────────────────┘
```

---

## 🔧 AWS Services Used

| Service | Purpose |
|---|---|
| **Launch Template** | Defines the exact EC2 configuration for all ASG instances |
| **Auto Scaling Group** | Maintains desired instance count; replaces unhealthy instances |
| **Application Load Balancer** | Distributes HTTP traffic across all healthy instances |
| **Target Group** | Tracks instance health and routes requests from ALB |
| **CloudWatch Alarms** | Triggers scale-out when CPU > 80%, scale-in when CPU < 30% |
| **EC2** | Web server instances launched and managed by ASG |

---

## 🚀 Step-by-Step Build

### 1. Create Launch Template

```bash
# Creates a launch template that ASG will use to spawn instances
bash scripts/01-launch-template.sh

# What it configures:
# - AMI: Latest Amazon Linux 2
# - Instance type: t3.micro
# - Security group: allows port 80 from ALB-SG only
# - User data: installs Apache, creates /health endpoint
# - IAM instance profile: SSM access (no SSH keys needed)
```

### 2. Create Target Group

```bash
bash scripts/02-target-group.sh

# Health check: GET /health → expects HTTP 200
# Healthy threshold: 2 checks
# Unhealthy threshold: 3 checks
# Interval: 30 seconds
```

### 3. Create Application Load Balancer

```bash
bash scripts/03-alb.sh

# Internet-facing, HTTP listener on port 80
# Deployed across 2+ public subnets (multi-AZ)
# Routes all traffic to target group
```

### 4. Create Auto Scaling Group

```bash
bash scripts/04-asg.sh

# Min=2, Max=6, Desired=2
# Attaches to ALB target group
# Spans 2 Availability Zones
# Replaces any instance that fails ALB health check
```

### 5. Create Scaling Policies

```bash
bash scripts/05-scaling-policies.sh

# Scale-OUT: If avg CPU > 80% for 2 minutes → add 2 instances
# Scale-IN:  If avg CPU < 30% for 5 minutes → remove 1 instance
# Cooldown: 300 seconds after each scaling event
```

---

## 🧪 Load Test — Verify Auto Scaling

Once deployed, simulate high CPU to trigger scale-out:

```bash
# SSH into one of the instances via SSM Session Manager
# Then run a CPU stress test:

# Install stress tool
sudo yum install -y stress

# Generate CPU load for 5 minutes
sudo stress --cpu 4 --timeout 300

# Watch CloudWatch → EC2 → CPU Utilization
# After ~2 minutes above 80%, a new instance should launch
```

Or use Apache Bench from your local machine:
```bash
# Replace with your ALB DNS name
ab -n 100000 -c 100 http://YOUR-ALB-DNS-NAME/
```

---

## 📁 Repository Structure

```
03-auto-scaling-load-balancer/
├── README.md
├── scripts/
│   ├── 01-launch-template.sh      # Create launch template
│   ├── 02-target-group.sh         # Create ALB target group
│   ├── 03-alb.sh                  # Create Application Load Balancer
│   ├── 04-asg.sh                  # Create Auto Scaling Group
│   └── 05-scaling-policies.sh     # Add CPU-based scaling policies
└── docs/
    └── scaling-behavior.md        # Notes on scale-in/out timing
```

---

## 💡 Key Takeaways

1. **ASG replaces unhealthy instances automatically** — if an instance fails the ALB health check, ASG terminates it and launches a replacement
2. **ALB health checks ≠ EC2 status checks** — an instance can be "running" but fail the HTTP health check; ASG will still replace it
3. **Scale-out is faster than scale-in** — AWS uses conservative scale-in to avoid terminating instances during traffic spikes
4. **Launch templates vs launch configurations** — always use Launch Templates (launch configurations are legacy and deprecated)
5. **Cooldown periods prevent thrashing** — without them, ASG can add/remove instances in rapid cycles

---

## 🔗 Related Projects

- [02 - Highly Available Multi-Tier Web Application](../02-ha-multitier-webapp)
- [06 - EC2 Launch Template & AMI Management](../06-ec2-launch-template-ami)
- [07 - CloudWatch Monitoring Dashboard](../07-cloudwatch-monitoring-dashboard)

---

*Built by Abdul Nazir Sadaat | AWS Cloud Engineer | Rancho Cordova, CA*
