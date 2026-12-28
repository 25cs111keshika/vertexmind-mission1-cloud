# vertexmind-mission1-cloud
## Cloud Service Models
•⁠  ⁠*IaaS (Infrastructure as a Service):* You manage the OS, runtime, and app while the provider manages hardware and virtualization (e.g., Amazon EC2).
•⁠  ⁠*PaaS (Platform as a Service):* The provider manages OS, runtime, patching, and scaling while you deploy code (e.g., AWS Elastic Beanstalk).
•⁠  ⁠*SaaS (Software as a Service):* Fully managed software used in the browser with no infrastructure work (e.g., Gmail).

## Shared Responsibility Summary
| Layer | IaaS | PaaS | SaaS |
| :--- | :--- | :--- | :--- |
| Physical hardware & virtualization | Provider | Provider | Provider |
| OS & runtime patching | Customer | Provider | Provider |
| Application code & data | Customer | Customer | Customer |

## Architecture Diagram
Browser -> Security Group (TCP 80: 0.0.0.0/0, TCP 22: My IP) -> EC2 Instance (User Data -> HTTP server)

## Deployment & Security Notes
•⁠  ⁠*Account hygiene:* Root MFA enabled, IAM admin user created, billing/zero-spend budget alert configured.
•⁠  ⁠*Deployment:* Launched in ⁠ <region> ⁠ (⁠ <instance-type> ⁠, ⁠ <AMI> ⁠) using a user-data script to serve HTTP on port 80.
•⁠  ⁠*Cleanup:* Instance stopped/terminated after verification to avoid charges.
•⁠  ⁠*Troubleshooting:* If HTTP timed out initially, verified inbound TCP 80 in the security group and confirmed the web server service was active.
