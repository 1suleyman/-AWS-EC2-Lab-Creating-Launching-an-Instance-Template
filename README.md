# 🚀 AWS EC2 Lab – Creating & Launching an Instance Template

In this lab, I learned how to **create an EC2 Launch Template** — a reusable configuration that allows faster and more consistent EC2 deployments.
I created a custom security group, defined instance settings, added a user data script that installs Docker and runs a container, and launched an EC2 instance from the template.

---

## 📋 Lab Overview

**Goal:**

* Create and configure a custom **EC2 Launch Template**
* Build and assign a **Security Group** with specific inbound rules
* Use **User Data** to automatically install and run Docker containers on startup
* Launch an EC2 instance directly from the template

**Learning Outcomes:**

* Understand how **Launch Templates** simplify EC2 provisioning
* Configure **network and security** settings in a reusable format
* Automate **post-launch software setup** using Bash scripts
* Manage parameters like **storage, tags, and encryption** for instances

---

## 🛠 Step-by-Step Journey

### Step 1 – Log In & Set Region

Used credentials to sign into the **AWS Management Console**, then confirmed the region as **US East (N. Virginia) – us-east-1**.
✅ Environment ready.

---

### Step 2 – Create Security Group

1. Navigate to **VPC → Security Groups → Create Security Group**
2. Configure as follows:

| Setting                 | Value       |
| ----------------------- | ----------- |
| **Security group name** | `kk-launch` |
| **Description**         | `kk-launch` |
| **VPC**                 | Default     |

3. Add inbound rules:

| Type | Protocol | Port | Source                                                             |
| ---- | -------- | ---- | ------------------------------------------------------------------ |
| HTTP | TCP      | 80   | `0.0.0.0/0`                                                        |
| SSH  | TCP      | 22   | `<your terminal IP>/32` *(obtained via `curl http://ifconfig.io`)* |

✅ Security group created successfully.

---

### Step 3 – Create EC2 Launch Template

1. Go to **EC2 → Launch Templates → Create Launch Template**
2. Configure basic settings:

| Field                    | Value                              |
| ------------------------ | ---------------------------------- |
| **Launch template name** | `kk-launch`                        |
| **AMI**                  | Ubuntu                             |
| **Instance type**        | `t3.micro`                         |
| **KMS key**              | `kk-lab` (for optional encryption) |

3. Configure **Storage:**

| Volume      | Size   | Type | Device Name | IOPS | Throughput | Delete on Termination |
| ----------- | ------ | ---- | ----------- | ---- | ---------- | --------------------- |
| Root Volume | 10 GiB | gp3  | `/dev/sda1` | 3000 | 125 MB/s   | ✅ Yes                 |

4. Assign the **Security Group:**
   → `kk-launch`

5. Add **Tag:**

   ```
   Key: Name
   Value: kk-launch
   Resource Type: Instance
   ```

6. Add **User Data Script:**

   ```bash
   #!/bin/bash
   yum update -y
   yum install docker -y
   systemctl start docker
   systemctl enable docker
   curl -fsSL https://get.docker.com -o get-docker.sh
   sh get-docker.sh
   docker run -d -p 80:80 containous/whoami
   ```

   *(This installs Docker & Docker Compose, then launches a “Who Am I” container that responds on port 80.)*

✅ Launch Template `kk-launch` created successfully.

---

### Step 4 – Launch Instance from Template

1. Navigate to **EC2 → Launch Templates**
2. Select **kk-launch**
3. Click **Actions → Launch instance from template**
4. Keep defaults and click **Launch instance**

✅ EC2 instance successfully created from the launch template.

---

### Step 5 – Verify Results

* Instance state: **Running**
* Security group: `kk-launch`
* Port 80 open — accessible via public IP
* Docker container (`whoami`) running and responding to HTTP requests

✅ All components working as expected.

---

## 🏁 End of Lab

### ✅ Key Actions Summary

| Task                     | Action                                  |
| ------------------------ | --------------------------------------- |
| Create Security Group    | Allow ports 22 (SSH) & 80 (HTTP)        |
| Generate Launch Template | EC2 → Launch Templates → Create         |
| Configure AMI & Type     | Ubuntu, `t3.micro`                      |
| Add Volume               | 10 GiB gp3 `/dev/sda1`                  |
| Add User Data            | Docker install + container start script |
| Launch from Template     | Actions → Launch instance from template |
| Verify                   | Confirm container running on port 80    |

---

### 💡 Notes / Tips

* **Launch Templates** make EC2 deployments faster, reproducible, and scalable.
* **User Data** can automate configuration tasks (like installing packages or running scripts).
* For production, limit SSH to trusted IPs instead of `0.0.0.0/0`.
* **gp3** volumes offer customizable performance (IOPS + throughput).
* **Docker WhoAmI container** helps test HTTP connectivity quickly.

---

### ✅ References

* [AWS EC2 Launch Templates](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-templates.html)
* [Working with Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
* [EC2 User Data Scripts](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
* [Docker “WhoAmI” Test Image](https://hub.docker.com/r/containous/whoami)
