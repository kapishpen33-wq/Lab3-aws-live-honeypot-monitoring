# Cloud Security Lab: AWS Honeypot & Native Threat Monitoring

## Objective
The objective of this lab is to build a vulnerable live server in the cloud (Honeypot), capture live network telemetry, and engineer a native AWS detection and alerting pipeline to identify automated Brute Force attacks.

## Tools Used
* **Amazon EC2:** For hosting the live, publicly accessible Linux honeypot.
* **AWS VPC Flow Logs:** For capturing raw network telemetry at the subnet level.
* **AWS CloudWatch:** For log aggregation, metric filtering, and alarm generation.
* **Amazon SNS:** For dispatching real-time email alerts.

## MITRE ATT&CK Mapping
* **Tactic:** Initial Access, Credential Access
* **Technique:** Valid Accounts (T1078), Brute Force (T1110)

## Lab Steps
### 1. Infrastructure Deployment (The Trap)
* Provisioned an Amazon Linux `t3.micro` EC2 instance.
* Configured the attached Security Group to intentionally expose SSH (Port 22) to the public internet (`0.0.0.0/0`) to attract automated botnet scanners.

### 2. Telemetry Ingestion
* Enabled **VPC Flow Logs** on the default VPC to monitor network traffic hitting the honeypot.
* Created a dedicated IAM Role allowing the VPC to securely publish network data directly into a custom **CloudWatch Log Group** (`/aws/vpc/honeypot-logs`).

### 3. Detection Engineering (CloudWatch)
* Analyzed the raw log stream matrix to identify malicious traffic patterns.
* Authored a custom **CloudWatch Metric Filter** to isolate specific attack signatures:
  `[version, account, eni, source, destination, srcport, destport="22", protocol, packets, bytes, windowstart, windowend, action="ACCEPT", flowlogstatus]`

### 4. Automated Alerting (SNS)
* Engineered a **CloudWatch Alarm** linked to the custom metric, configured to trigger when anomalous SSH connection attempts crossed a static threshold within a 60-second window.
* Integrated **Amazon SNS (Simple Notification Service)** to dispatch a real-time incident alert via email upon alarm activation.

### 5. Troubleshooting & Architectural Insights
* **Network vs. OS Layer Logging:** Initially designed the metric filter to trigger on `action="REJECT"`. However, a deep dive into AWS architecture revealed a critical structural nuance: VPC Flow Logs capture telemetry at the Elastic Network Interface (ENI) / Security Group level, not the internal OS layer. 
* Because the Security Group was intentionally configured to allow the traffic, the VPC logged an `ACCEPT`. The Amazon Linux OS handled the actual cryptographic authentication rejection. The filter logic was successfully refactored to `action="ACCEPT"` to capture the network-level connection phase of the Brute Force attempt.

## Results
*Successfully captured live, automated attack traffic, routed the network telemetry through CloudWatch, and triggered a real-time SNS email alert confirming the detection pipeline is fully operational.*

<img width="1440" height="900" alt="Screenshot 2026-02-26 at 6 43 36 PM" src="https://github.com/user-attachments/assets/a3a13e9d-038a-4ff8-a95f-e7e6d4e09dc9" />

<img width="1440" height="900" alt="Screenshot 2026-02-26 at 6 43 59 PM" src="https://github.com/user-attachments/assets/7a3e6552-41db-40de-8105-ef76fc51bab2" />


