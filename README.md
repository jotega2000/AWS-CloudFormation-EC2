\# AWS CloudFormation — Secure Multi-AZ EC2 Deployment



\## Project Overview



This project demonstrates the automated deployment of secure Amazon EC2 infrastructure across two Availability Zones using AWS CloudFormation and Infrastructure as Code (IaC).



The architecture implements private application servers, controlled administrative access through a bastion host, encrypted storage, network segmentation, and restrictive inbound security group rules.



This hands-on project was completed as part of my Cloud Engineering Academy training.



\## Project Objectives



\- Automate EC2 infrastructure deployment using AWS CloudFormation.

\- Deploy application servers across two Availability Zones.

\- Prevent direct public exposure of application servers.

\- Implement least-privilege inbound network access.

\- Enforce Instance Metadata Service Version 2 (IMDSv2).

\- Enable EBS encryption.

\- Establish secure SSH connectivity through a bastion host.

\- Validate cross-AZ network connectivity.

\- Independently verify deployed security configurations.



\## Architecture



```mermaid

flowchart TD

&#x20;   A\[Windows Workstation]

&#x20;   subgraph VPC\["AWS VPC - 10.0.0.0/16"]

&#x20;       subgraph PUB\["Public Subnet"]

&#x20;           B\[Bastion Server]

&#x20;       end

&#x20;       subgraph AZ1\["Private Subnet - us-east-2a"]

&#x20;           C\[App-Server-1]

&#x20;           E\[Encrypted EBS gp3]

&#x20;           C --- E

&#x20;       end

&#x20;       subgraph AZ2\["Private Subnet - us-east-2b"]

&#x20;           D\[App-Server-2]

&#x20;           F\[Encrypted EBS gp3]

&#x20;           D --- F

&#x20;       end

&#x20;       B -->|SSH TCP 22| C

&#x20;       C -->|ICMP Echo Request| D

&#x20;   end

&#x20;   A -->|Secure SSH Tunnel| B

```



\## Technologies Used



| Technology | Purpose |

|---|---|

| AWS CloudFormation | Infrastructure as Code |

| Amazon EC2 | Compute infrastructure |

| Amazon VPC | Network isolation |

| AWS Security Groups | Network access control |

| Amazon EBS | Encrypted block storage |

| Amazon Linux 2023 | Server operating system |

| AWS CLI | Deployment and verification |

| SSH ProxyCommand | Secure administrative access |

| YAML | Infrastructure template |

| PowerShell | Local administration |

| Git and GitHub | Version control |



\## Infrastructure Configuration



| Configuration | App-Server-1 | App-Server-2 |

|---|---|---|

| AWS Region | us-east-2 | us-east-2 |

| Availability Zone | us-east-2a | us-east-2b |

| Instance Type | t3.micro | t3.micro |

| Operating System | Amazon Linux 2023 | Amazon Linux 2023 |

| Subnet Type | Private | Private |

| Public IP | None | None |

| EBS Volume | 8 GiB gp3 | 8 GiB gp3 |

| EBS Encryption | Enabled | Enabled |

| IMDSv2 | Required | Required |



\## Security Architecture



\### 1. Network Segmentation



Both application servers are deployed in private subnets without public IP addresses.



Administrative access is established through an existing bastion host.



\### 2. Least-Privilege Inbound Access



Security group references are used instead of unrestricted IP-based inbound access.



| Source | Destination | Protocol |

|---|---|---|

| Bastion Security Group | App-Server-1 | TCP 22 |

| App-Server-1 Security Group | App-Server-2 | ICMP Type 8, Code 0 |



Neither application server permits unrestricted public inbound traffic.



\### 3. Secure SSH Access



SSH ProxyCommand enables administrative access to App-Server-1 through the bastion host.



The SSH private key remains on the local workstation during the connection.



\### 4. Data Encryption



Both application servers use encrypted 8 GiB gp3 EBS volumes, protecting data at rest.



\### 5. Instance Metadata Security



IMDSv2 is enforced on both EC2 instances to reduce exposure to metadata-related attacks.



\### 6. SSH Host Identity Verification



The ED25519 host fingerprint presented during SSH authentication was independently compared with the AWS EC2 console output.



The fingerprints matched successfully.



\## Deployment Instructions



\### Prerequisites



\- AWS account

\- Configured AWS CLI

\- Existing VPC

\- Two private subnets in separate Availability Zones

\- Existing bastion host and security group

\- Existing EC2 SSH key pair

\- Appropriate AWS permissions



\### Validate the CloudFormation Template



```powershell

aws cloudformation validate-template --template-body file://ec2.yaml --region us-east-2

```



\### Deploy the Infrastructure



Replace the placeholder values with your existing AWS resource IDs.



```powershell

aws cloudformation create-stack `

&#x20; --stack-name ec2-app-stack `

&#x20; --template-body file://ec2.yaml `

&#x20; --parameters `

&#x20; ParameterKey=VpcId,ParameterValue=YOUR\_VPC\_ID `

&#x20; ParameterKey=PrivateSubnet1Id,ParameterValue=YOUR\_SUBNET\_1\_ID `

&#x20; ParameterKey=PrivateSubnet2Id,ParameterValue=YOUR\_SUBNET\_2\_ID `

&#x20; ParameterKey=BastionSecurityGroupId,ParameterValue=YOUR\_BASTION\_SG\_ID `

&#x20; ParameterKey=KeyName,ParameterValue=bastion `

&#x20; --region us-east-2

```



\### Wait for Deployment



```powershell

aws cloudformation wait stack-create-complete --stack-name ec2-app-stack --region us-east-2

```



\### Verify Stack Outputs



```powershell

aws cloudformation describe-stacks --stack-name ec2-app-stack --region us-east-2 --query "Stacks\[0].Outputs" --output table

```



\## Infrastructure Validation Results



| Security and Deployment Test | Result |

|---|---|

| CloudFormation template validation | PASS |

| CloudFormation stack deployment | PASS |

| Multi-AZ EC2 deployment | PASS |

| Private IP configuration | PASS |

| No public application server IPs | PASS |

| IMDSv2 enforcement | PASS |

| Bastion SSH connectivity | PASS |

| Cross-AZ ICMP connectivity | PASS |

| EBS encryption | PASS |

| Inbound security group verification | PASS |

| SSH host fingerprint verification | PASS |



\## Network Performance Results



An ICMP connectivity test was performed from App-Server-1 to App-Server-2.



| Metric | Result |

|---|---|

| Packets Transmitted | 4 |

| Packets Received | 4 |

| Packet Loss | 0% |

| Minimum Latency | 0.814 ms |

| Average Latency | 0.906 ms |

| Maximum Latency | 1.163 ms |



The test confirmed successful private network connectivity across two Availability Zones.



\## Security Considerations and Future Improvements



This project is a learning environment rather than a production-ready deployment.



Potential improvements include:



\- Restrict outbound security group traffic.

\- Replace bastion-based SSH with AWS Systems Manager Session Manager.

\- Verify SSH host fingerprints before accepting initial connections.

\- Enable centralized logging and monitoring.

\- Implement VPC Flow Logs.

\- Integrate AWS Config for continuous compliance monitoring.

\- Implement automated security scanning in a CI/CD pipeline.

\- Add application-level redundancy and load balancing.



\## Key Lessons Learned



This project reinforced that successful infrastructure deployment does not automatically mean the infrastructure is secure.



Security controls must be independently validated after deployment.



I gained practical experience in deploying private cloud infrastructure, implementing network access controls, protecting storage, securing administrative access, and validating infrastructure configurations using the AWS CLI.



I also learned how Infrastructure as Code supports repeatability, consistency, security standardization, and infrastructure lifecycle management.



\## Resource Cleanup



To avoid unnecessary AWS charges, delete the application stack when the lab is no longer required.



```powershell

aws cloudformation delete-stack --stack-name ec2-app-stack --region us-east-2

```



```powershell

aws cloudformation wait stack-delete-complete --stack-name ec2-app-stack --region us-east-2

```



The existing VPC and bastion host are managed separately.



\## Skills Demonstrated



\- AWS Cloud Engineering

\- Cloud Security Engineering

\- Infrastructure as Code

\- AWS CloudFormation

\- Secure EC2 Deployment

\- Network Segmentation

\- Security Group Configuration

\- Encryption at Rest

\- Linux Administration

\- SSH Tunneling

\- Infrastructure Security Validation

\- AWS CLI

\- Git and GitHub



\## Author



\*\*Julius Otega\*\*



B.S. Cybersecurity and Information Assurance



Cloud Engineering | Cloud Security | Infrastructure as Code | DevSecOps



\[LinkedIn](https://www.linkedin.com/in/julius-otega-17632913/)



\[GitHub](https://github.com/jotega2000)



\## Acknowledgements



Cloud Engineering Academy — Soleyman Shahir



\## Disclaimer



This project was developed for educational and professional portfolio purposes. Sensitive credentials and environment-specific resource identifiers have been omitted from the documentation.



