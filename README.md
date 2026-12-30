<img width="287" height="150" alt="architecture" src="https://github.com/user-attachments/assets/c23f03d0-5dca-43a5-9cec-dd82e5440888" /># Lab 02: Building a Secure 2-Tier Web Application in Azure

**Author:** Howells Ekwueme · **Level:** Beginner · **Time:** 60 minutes

## Overview

This lab builds an IaaS network with a web server in a public subnet and a database server in a private subnet, protected by Network Security Groups (NSGs). No web or database software is installed; the focus is network design and access control.

**Skills demonstrated:** virtual networking, subnet design, Linux VM deployment, NSG rules, jump-host access and connectivity testing.

## Business Problem and Solution

**Problem:** A business needs a web application that customers can reach, without exposing the database behind it to the internet.

| Business need | How this design helps |
|---|---|
| Protect sensitive data | The database server has no public IP. |
| Limit the impact of an attack | Separate subnets and NSG rules restrict what can reach the database. |
| Keep administration controlled | The database is reached only through the web server. |
| Support growth | Each tier can be changed or scaled separately. |

**Limitations:** This is a learning design with one VM per tier and no high availability, backups or monitoring. A compromised web server could still reach the database.

## Architecture
![Uploa<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 470" font-family="Arial, sans-serif" font-size="13" text-anchor="middle" fill="#1b1b1b">
<defs><marker id="a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#333"/></marker></defs>
<rect width="900" height="470" fill="#fff"/>
<g stroke="#0078d4" stroke-width="1.5">
<rect x="250" y="20" width="630" height="430" rx="10" fill="#f3f9fd"/>
<rect x="275" y="60" width="580" height="370" rx="8" fill="#e8f3fc"/>
<rect x="305" y="100" width="520" height="130" rx="8" fill="#fff" stroke-dasharray="6 4"/>
<rect x="305" y="285" width="520" height="130" rx="8" fill="#fff" stroke-dasharray="6 4"/>
<rect x="450" y="135" width="230" height="75" rx="6" fill="#deecf9"/>
<rect x="450" y="320" width="230" height="75" rx="6" fill="#deecf9"/>
<rect x="20" y="140" width="150" height="65" rx="6" fill="#fff"/>
</g>
<g font-weight="bold">
<text x="565" y="45">Resource group: rg-lab02-yourname (East US)</text>
<text x="565" y="85">VNet: vnet-lab02 (10.0.0.0/16)</text>
<text x="565" y="122">Public subnet: snet-web (10.0.1.0/24)</text>
<text x="565" y="307">Private subnet: snet-db (10.0.2.0/24)</text>
<text x="565" y="162">vm-web-01</text>
<text x="565" y="347">vm-db-01</text>
<text x="95" y="170">Internet</text>
</g>
<text x="95" y="190">Administrator / users</text>
<text x="565" y="182">Public IP + NSG</text>
<text x="565" y="200">Inbound: SSH 22, HTTP 80</text>
<text x="565" y="367">Private IP 10.0.2.4, no public IP</text>
<text x="565" y="385">NSG: vm-db-01-nsg</text>
<g stroke="#333" stroke-width="1.5" fill="none" marker-end="url(#a)">
<path d="M170 172H450"/>
<path d="M565 210V320"/>
</g>
<text x="210" y="162" font-size="12">1. SSH / HTTP</text>
<text x="720" y="255" font-size="12">2. Allowed: 10.0.1.0/24</text>
<text x="720" y="273" font-size="12">Other VNet traffic: denied</text>
</svg>
ding architecture.svg…]()


## Prerequisites

- An active Azure subscription (VMs and public IPs may incur charges)
- A terminal with an SSH client

## Implementation

### 1. Create the virtual network

1. Search for **Virtual networks** and select **Create**.
2. Create the resource group `rg-lab02-yourname`. Name the network `vnet-lab02`, region **East US**.
3. Set the address space to `10.0.0.0/16`.
4. Add subnets `snet-web` (`10.0.1.0/24`) and `snet-db` (`10.0.2.0/24`).
5. Select **Review + create**, then **Create**.

### 2. Deploy the web and database servers

Create two virtual machines in `rg-lab02-yourname`, both in **East US** on `vnet-lab02`, with size `Standard_B1s`, username `azureuser` and SSH key `key-lab02`.

| Setting | `vm-web-01` | `vm-db-01` |
|---|---|---|
| Image | Ubuntu Server LTS | Ubuntu Server LTS |
| Subnet | `snet-web` | `snet-db` |
| Public IP | New (Standard) | **None** |
| Inbound ports | SSH (22), HTTP (80) | SSH (22) |

Download the private key (`.pem`) when prompted.

> The original lab specifies Ubuntu 20.04 LTS, which is past standard support. Use a newer LTS release such as 24.04.

### 3. Restrict access to the database

Open `vm-db-01` > **Networking** > its NSG > **Inbound security rules** > **Add**. Create both rules:

| Priority | Name | Source | Ports | Action |
|---|---|---|---|---|
| 100 | `Allow-Web-Subnet` | IP addresses: `10.0.1.0/24` | `*` | Allow |
| 200 | `Deny-Other-VNet` | Service tag: `VirtualNetwork` | `*` | Deny |

The deny rule is required. Azure's default `AllowVnetInBound` rule otherwise permits traffic from anywhere in the virtual network.

## Validation

1. Note the private IP of `vm-db-01` (expected: `10.0.2.4`).
2. Connect to the web server:

```bash
chmod 400 key-lab02.pem
ssh -i key-lab02.pem azureuser@<web-public-ip>
```

3. From the web server, run `ping -c 4 10.0.2.4`. **Expected result:** four replies.
4. In the Azure Portal, confirm `vm-db-01` has no public IP and both NSG rules are listed.

**Optional:** to SSH to the database without copying your key to the web server, run these on your own computer:

```bash
ssh-add key-lab02.pem
ssh -J azureuser@<web-public-ip> azureuser@10.0.2.4
```

## Security Considerations

- Restrict SSH on `vm-web-01` to your own public IP, not **Any**.
- Never copy the private key to a server or commit it to GitHub. Add `*.pem` to `.gitignore`.
- Once a database is installed, allow only its port (`3306` or `5432`) and any admin access you need.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Ping fails | Check both VMs are running, in `vnet-lab02`, in the correct subnets, and that the allow rule is correct. |
| Cannot SSH to `vm-db-01` directly | Expected: it has no public IP. Go through `vm-web-01`. |

## Cleanup

Delete the resource group `rg-lab02-yourname` to remove all lab resources and stop charges.
