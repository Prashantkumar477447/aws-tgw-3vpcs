# aws-tgw-3vpcs
# 🌐 AWS Transit Gateway Connecting 3 VPCs

This repository demonstrates how to set up an **AWS Transit Gateway (TGW)** to interconnect **three separate VPCs**. Using a Transit Gateway simplifies network management and enables secure communication between multiple VPCs without creating complex peering connections.

---

![27665d95c97d4ac2aa20ce1b1e610df6 1](https://github.com/user-attachments/assets/5f126890-7b81-4e67-bd8f-2d52a902c3f4)

![59d7141e49a44e3e878586c2e09d3e55 1](https://github.com/user-attachments/assets/afe9933d-e8f9-449d-b458-25ac6421a90a)

## 📌 Features

* Centralized **Transit Gateway** for VPC connectivity
* Connect **three VPCs** in the same or different regions (inter-region optional)
* Enables **routing between VPCs** using TGW route tables
* Optional **VPN or Direct Connect** attachment to extend on-prem networks
* Reduces complexity vs. multiple VPC peering connections

---

## 🛠️ Prerequisites

* AWS Account with IAM permissions for:

  * EC2, VPC, Transit Gateway, Route Tables
* Three existing VPCs (or create new ones):

  * Each with at least one subnet and route table
* Understanding of **VPC routing, subnets, and CIDR blocks**

---

## 🏗️ Architecture Overview

```
            ┌─────────────┐
            │ Transit GW  │
            └─────────────┘
              │      │      │
              │      │      │
         ┌────▼───┐ ┌▼─────┐ ┌▼─────┐
         │ VPC 1  │ │ VPC 2 │ │ VPC 3 │
         │ 10.0.0.0/16 │ 10.1.0.0/16 │ 10.2.0.0/16 │
         └────────┘ └────────┘ └────────┘
```

---

## 🚀 Deployment Steps (AWS GUI)

### 1️⃣ Create Transit Gateway

1. Login to [AWS Management Console](https://console.aws.amazon.com/).
2. Go to **VPC → Transit Gateways → Create Transit Gateway**.
3. **Name** → `my-tgw`
4. Set **Amazon side ASN** (optional, default: 64512)
5. Enable **Default Route Table Association & Propagation** (recommended)
6. Click **Create Transit Gateway**

![9f4b1fa213c34e01b21e64fd68f9e3c3 1](https://github.com/user-attachments/assets/963580e6-6393-42dc-b4f1-59ae902881cf)

---

### 2️⃣ Attach VPCs to Transit Gateway

1. Go to **Transit Gateway Attachments → Create attachment**
2. **Attachment type** → VPC
3. **VPC** → Select your VPC (repeat for all 3 VPCs)
4. **Subnet** → Choose at least one subnet per VPC for TGW attachment
5. Click **Create attachment**

![58a967728ae4486189c5da9a4439343b 1](https://github.com/user-attachments/assets/834ba25d-ebfb-4940-83fd-8f9db211e50f)

---

### 3️⃣ Configure Route Tables

1. Go to **Transit Gateway Route Tables → Create route table** (optional if using default)
2. Associate **all VPC attachments** to this route table
3. Add routes in each VPC’s **route table** pointing to the Transit Gateway:

   * Example for VPC1:

     ```
     Destination: 10.1.0.0/16 → Target: Transit Gateway
     Destination: 10.2.0.0/16 → Target: Transit Gateway
     ```
4. Repeat for VPC2 and VPC3

---

### 4️⃣ Test Connectivity

1. Launch EC2 instances in each VPC
2. Ensure **security groups** allow ICMP (ping) or TCP traffic
3. Test communication between EC2 instances in different VPCs


![db980065e53648058db9cf69236daa5f 1](https://github.com/user-attachments/assets/96e2d173-ad88-4bde-a8c0-23e1a43da653)

![11d0aba59b7240ae9a4391777cffc93a 1](https://github.com/user-attachments/assets/5e77bbb8-a117-4bbd-8c4b-a65a2c83fc80)


---

## 🔄 Updating TGW

* To add a new VPC: create a new **TGW attachment** and update **route tables**
* To remove a VPC: detach it and remove corresponding routes

---

## 🔐 Best Practices

* Use **non-overlapping CIDR blocks** for all VPCs
* Monitor **CloudWatch metrics** for Transit Gateway throughput
* Use **TGW route tables** for central routing management
* Optionally, attach **VPN or Direct Connect** to TGW for hybrid connectivity

---


