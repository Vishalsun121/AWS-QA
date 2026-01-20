# AWS-QA
Questions Answers of AWS

🔰 AWS BASICS – Scenario Based (1–25)
1. EC2 not reachable after launch. What will you check?

Answer:

Security Group inbound rules (SSH/HTTP allowed?)

Instance is in running state

Correct key pair used

Instance is in public subnet

Route table has Internet Gateway

2. You stopped an EC2 instance. Will data be lost?

Answer:

EBS root volume → Data safe

Instance store → Data lost

Public IP will change

3. Difference between Stop and Terminate EC2?

Answer:

Stop: Instance can restart, data preserved

Terminate: Instance deleted permanently

4. Website should be publicly accessible. Which AWS service?

Answer:

EC2 + Security Group + Internet Gateway
OR

S3 static website hosting

5. Need cheap storage for infrequently accessed data?

Answer:

S3 IA or S3 Glacier

6. User wants temporary AWS access. What to use?

Answer:

IAM Role (temporary credentials)

7. Accidentally deleted an S3 object. How to recover?

Answer:

Enable S3 Versioning

8. EC2 CPU utilization is very high. What do you do?

Answer:

Scale vertically (bigger instance)

Scale horizontally using Auto Scaling Group

9. Need secure access to AWS console?

Answer:

Enable MFA for IAM users

10. Multiple users need limited S3 access?

Answer:

IAM Policy with least privilege

11. Why Security Groups are stateful?

Answer:

Return traffic is automatically allowed

12. Which service provides DNS?

Answer:

Amazon Route 53

13. Application data needs shared storage across EC2s?

Answer:

Amazon EFS

14. Need block storage for EC2?

Answer:

Amazon EBS

15. One EC2 needs high IOPS storage?

Answer:

Provisioned IOPS EBS (io1/io2)

16. Need serverless compute?

Answer:

AWS Lambda

17. Logs from EC2 must be stored centrally?

Answer:

Amazon CloudWatch Logs

18. How to monitor EC2 memory?

Answer:

Install CloudWatch Agent

19. Need object-level storage?

Answer:

Amazon S3

20. EC2 instance rebooted. Data missing. Why?

Answer:

Data was stored on instance store

21. Need encryption at rest for S3?

Answer:

Enable SSE-S3 or SSE-KMS

22. IAM user deleted EC2 accidentally. Prevention?

Answer:

Use IAM policies + permissions boundaries

23. Application deployed in one AZ, AZ failed. What happens?

Answer:

Application goes down

Use Multi-AZ deployment

24. Need billing alerts?

Answer:

AWS Budgets + CloudWatch alarms

25. Root account best practice?

Answer:

Don’t use root account

Enable MFA

⚙️ INTERMEDIATE AWS SCENARIOS (26–70)
26. Application traffic suddenly increases. What service?

Answer:

Auto Scaling Group

27. Load evenly traffic across EC2?

Answer:

Application Load Balancer

28. Want to route traffic based on path?

Answer:

Application Load Balancer

29. Need TCP load balancing?

Answer:

Network Load Balancer

30. One AZ fails, application still running. How?

Answer:

ALB + ASG in multiple AZs

31. Database needs automatic failover?

Answer:

RDS Multi-AZ

32. Read-heavy database workload?

Answer:

RDS Read Replicas

33. Database admin access not required?

Answer:

Use RDS instead of EC2 DB

34. Need NoSQL database?

Answer:

DynamoDB

35. DynamoDB sudden traffic spike handling?

Answer:

On-demand capacity mode

36. Need caching for faster reads?

Answer:

ElastiCache

37. User uploads image → triggers processing?

Answer:

S3 Event + Lambda

38. Application config should not be hardcoded?

Answer:

Use Parameter Store or Secrets Manager

39. Secrets should be rotated automatically?

Answer:

AWS Secrets Manager

40. Secure communication between services?

Answer:

IAM Roles + HTTPS

41. Need private connectivity to AWS?

Answer:

AWS Direct Connect

42. EC2 in private subnet needs internet?

Answer:

NAT Gateway

43. Need secure VPC-to-VPC communication?

Answer:

VPC Peering or Transit Gateway

44. Traffic must not go over internet?

Answer:

VPC Endpoint

45. How to isolate environments (dev/prod)?

Answer:

Separate VPCs or accounts

46. Need centralized logging across AWS?

Answer:

CloudWatch + S3 + Athena

47. Infrastructure as Code?

Answer:

AWS CloudFormation / Terraform

48. EC2 disk is full. Immediate action?

Answer:

Increase EBS volume size

49. Need backup automation?

Answer:

AWS Backup

50. Accidental resource deletion prevention?

Answer:

Enable termination protection

51. Which service audits API calls?

Answer:

AWS CloudTrail

52. S3 data must not be public?

Answer:

Block Public Access

53. Need CDN for faster delivery?

Answer:

CloudFront

54. CloudFront origin can be?

Answer:

S3 or ALB or EC2

55. Multi-region disaster recovery?

Answer:

Route 53 + replicated resources

56. Static website hosting?

Answer:

S3 + CloudFront

57. Application crashes after deployment?

Answer:

Rollback using deployment strategies

58. Need blue-green deployment?

Answer:

ALB + target groups

59. API management?

Answer:

API Gateway

60. Serverless REST API?

Answer:

API Gateway + Lambda

61. Need scheduled task execution?

Answer:

EventBridge (CloudWatch Events)

62. EC2 underutilized. Cost optimization?

Answer:

Right-size instances

63. Long-term predictable workload?

Answer:

Reserved Instances

64. Fault tolerance design?

Answer:

Multi-AZ + Auto Scaling

65. Need high availability database?

Answer:

RDS Multi-AZ

66. Application needs message queue?

Answer:

Amazon SQS

67. Publish-subscribe model?

Answer:

Amazon SNS

68. Decouple microservices?

Answer:

SQS / SNS

69. File storage for Windows?

Answer:

Amazon FSx

70. Need centralized security control?

Answer:

AWS Organizations + SCP

🚀 ADVANCED / REAL-WORLD SCENARIOS (71–110)
71. Region-wide failure. What DR strategy?

Answer:

Multi-region active-passive or active-active

72. Zero-downtime deployment?

Answer:

Blue-Green or Canary deployment

73. Logs retention compliance?

Answer:

CloudWatch Logs retention policies

74. Security breach investigation?

Answer:

CloudTrail + GuardDuty

75. DDoS attack protection?

Answer:

AWS Shield + WAF

76. Restrict traffic based on country?

Answer:

AWS WAF geo-blocking

77. Sensitive data encryption?

Answer:

KMS-managed encryption

78. Centralized IAM for many accounts?

Answer:

AWS Organizations

79. Application latency increased?

Answer:

Enable CloudWatch metrics + X-Ray

80. Trace microservices calls?

Answer:

AWS X-Ray

81. Kubernetes on AWS?

Answer:

Amazon EKS

82. Containers without managing servers?

Answer:

AWS Fargate

83. CI/CD on AWS?

Answer:

CodeCommit, CodeBuild, CodeDeploy, CodePipeline

84. Rollback failed deployment?

Answer:

Automated rollback in CodeDeploy

85. Infrastructure drift detection?

Answer:

CloudFormation drift detection

86. Application config differs per environment?

Answer:

Parameter Store paths (/dev, /prod)

87. Lambda timeout issues?

Answer:

Increase timeout or move to EC2

88. Large file upload via API?

Answer:

Pre-signed S3 URL

89. Event-driven architecture?

Answer:

EventBridge + Lambda

90. Audit who deleted resource?

Answer:

CloudTrail logs

91. Store container images?

Answer:

Amazon ECR

92. Need immutable infrastructure?

Answer:

AMI-based deployments

93. Cost spike suddenly?

Answer:

Cost Explorer + Budgets

94. Application secrets leaked?

Answer:

Rotate secrets using Secrets Manager

95. Cross-account access?

Answer:

IAM Role with trust policy

96. High availability NAT?

Answer:

NAT Gateway per AZ

97. Performance testing AWS services?

Answer:

CloudWatch + Load testing tools

98. Disaster Recovery RTO/RPO?

Answer:

Depends on DR strategy (pilot light, warm standby)

99. Secure S3 access from VPC only?

Answer:

VPC Endpoint + bucket policy

100. Production incident response?

Answer:

CloudWatch alarms + SNS notifications

101. EC2 patching automation?

Answer:

AWS Systems Manager Patch Manager

102. Run commands on EC2 without SSH?

Answer:

Systems Manager Session Manager

103. Audit OS-level changes?

Answer:

Systems Manager Inventory

104. Hybrid cloud monitoring?

Answer:

CloudWatch Agent

105. Protect root account?

Answer:

MFA + no access keys

106. Enforce tagging policy?

Answer:

AWS Organizations tag policies

107. Encrypt EBS after creation?

Answer:

Create snapshot → encrypted volume

108. Backup EC2 automatically?

Answer:

AWS Backup

109. Application scaling based on queue?

Answer:

ASG scaling using SQS metrics

110. Design highly available architecture?

Answer:

Multi-AZ, Auto Scaling, ALB, backups

✅ If you want next:

📌 Only Telephonic Round Questions

📌 Only Real-Time Production Scenarios

📌 AWS + Linux Combined Scenarios

📌 AWS Diagram-Based Interview Questions

📌 Mock Interview (Q → You Answer → I Correct)

Just tell me 👍

Questions should Proper Scenario Based Answers should brief with explaination

Got it 👍
Below are PROPER, REAL INTERVIEW–STYLE AWS Scenario-Based Questions with brief but clear explanations.
Each answer follows this structure:

✔ What is the problem → ✔ What AWS service/feature to use → ✔ Why (short explanation)

This format is perfect for telephonic + technical rounds.

🔰 AWS BASIC SCENARIO-BASED (1–25)
1. An EC2 instance is running but you cannot SSH into it.

Answer:
Check Security Group, key pair, public IP, and route table.
Explanation: SSH requires port 22 open, correct key, internet access, and IGW in the route table.

2. You stopped an EC2 instance and restarted it. Public IP changed. Why?

Answer:
Public IP is released when an instance is stopped.
Explanation: AWS assigns a new public IP unless an Elastic IP is attached.

3. EC2 instance was terminated accidentally. Can data be recovered?

Answer:
No, if the root EBS volume had Delete on Termination = true.
Explanation: Termination permanently deletes the instance and attached storage.

4. You want to host a static website at low cost.

Answer:
Use S3 Static Website Hosting.
Explanation: S3 is serverless, cheap, and designed for static content.

5. A user needs temporary AWS access without sharing credentials.

Answer:
Use an IAM Role.
Explanation: Roles provide temporary credentials and are more secure than users.

6. Files must be accessible from multiple EC2 instances.

Answer:
Use Amazon EFS.
Explanation: EFS is a shared file system that multiple EC2s can mount.

7. An object was deleted from S3 by mistake.

Answer:
Enable S3 Versioning.
Explanation: Versioning keeps older copies of objects and allows recovery.

8. Application traffic suddenly increases.

Answer:
Use Auto Scaling Group.
Explanation: ASG automatically adds or removes EC2 instances based on load.

9. You want alerts when CPU usage crosses 80%.

Answer:
Use CloudWatch Alarm.
Explanation: CloudWatch monitors metrics and triggers alerts.

10. You want to restrict S3 access to specific users only.

Answer:
Use IAM policies.
Explanation: Policies define who can access which AWS resources.

11. Why is Security Group called stateful?

Answer:
Return traffic is automatically allowed.
Explanation: You don’t need separate inbound rules for responses.

12. Which service resolves domain names to IP addresses?

Answer:
Amazon Route 53.
Explanation: It is AWS’s DNS service.

13. You need block storage for an EC2 instance.

Answer:
Use Amazon EBS.
Explanation: EBS provides persistent block storage.

14. An application needs high disk IOPS.

Answer:
Use Provisioned IOPS EBS (io1/io2).
Explanation: These volumes are optimized for high performance.

15. Logs from multiple EC2s must be stored centrally.

Answer:
Use CloudWatch Logs.
Explanation: Centralized logging helps in monitoring and troubleshooting.

16. You want to run code without managing servers.

Answer:
Use AWS Lambda.
Explanation: Lambda is serverless and runs code on demand.

17. How to encrypt data stored in S3?

Answer:
Enable SSE-S3 or SSE-KMS.
Explanation: AWS encrypts data at rest automatically.

18. An EC2 instance reboots and data disappears.

Answer:
Data was stored on Instance Store.
Explanation: Instance store is temporary storage.

19. You want to monitor memory usage of EC2.

Answer:
Install CloudWatch Agent.
Explanation: Memory is not monitored by default.

20. Root account is being used daily. Is this correct?

Answer:
No.
Explanation: Root should be locked with MFA and not used for daily work.

21. Need billing alerts to avoid high charges.

Answer:
Use AWS Budgets.
Explanation: Budgets notify when spending crosses limits.

22. You want objects to be private by default in S3.

Answer:
Enable Block Public Access.
Explanation: Prevents accidental public exposure.

23. EC2 instance should not be deleted accidentally.

Answer:
Enable Termination Protection.
Explanation: Prevents accidental deletion.

24. Need cheap long-term archive storage.

Answer:
Use S3 Glacier.
Explanation: Designed for rarely accessed data.

25. Application should survive AZ failure.

Answer:
Deploy across multiple AZs.
Explanation: Improves availability and fault tolerance.

⚙️ INTERMEDIATE SCENARIOS (26–60)
26. Traffic must be distributed across EC2 instances.

Answer:
Use Application Load Balancer.
Explanation: ALB distributes HTTP/HTTPS traffic.

27. Traffic routing based on URL path.

Answer:
Use ALB path-based routing.
Explanation: Routes requests to different target groups.

28. Database must be highly available.

Answer:
Use RDS Multi-AZ.
Explanation: Provides automatic failover.

29. Database workload is read heavy.

Answer:
Use Read Replicas.
Explanation: Offloads read traffic from the main DB.

30. You want a NoSQL database with low latency.

Answer:
Use DynamoDB.
Explanation: Fully managed NoSQL service.

31. App performance is slow due to repeated DB reads.

Answer:
Use ElastiCache.
Explanation: Caching improves performance.

32. EC2 in private subnet needs internet.

Answer:
Use NAT Gateway.
Explanation: Allows outbound internet access securely.

33. Secure communication between VPCs.

Answer:
Use VPC Peering.
Explanation: Enables private connectivity.

34. Keep traffic inside AWS network.

Answer:
Use VPC Endpoint.
Explanation: Avoids public internet.

35. Application configuration differs per environment.

Answer:
Use Parameter Store.
Explanation: Centralized config management.

36. Sensitive secrets must be stored securely.

Answer:
Use Secrets Manager.
Explanation: Secure storage with rotation.

37. User uploads image → auto processing.

Answer:
Use S3 + Lambda trigger.
Explanation: Event-driven architecture.

38. Need content delivered faster globally.

Answer:
Use CloudFront.
Explanation: CDN caches content closer to users.

39. You want to track who deleted a resource.

Answer:
Use CloudTrail.
Explanation: Logs all API calls.

40. Protect app from SQL injection.

Answer:
Use AWS WAF.
Explanation: Filters malicious requests.

41. Need DDoS protection.

Answer:
Use AWS Shield.
Explanation: Protects against attacks.

42. CI/CD pipeline required.

Answer:
Use CodePipeline.
Explanation: Automates build and deployment.

43. Containers need orchestration.

Answer:
Use EKS.
Explanation: Managed Kubernetes.

44. Containers without server management.

Answer:
Use Fargate.
Explanation: Serverless container execution.

45. Application sends messages asynchronously.

Answer:
Use SQS.
Explanation: Decouples components.

46. Send notifications to many subscribers.

Answer:
Use SNS.
Explanation: Publish-subscribe model.

47. Need scheduled job execution.

Answer:
Use EventBridge.
Explanation: Runs tasks on schedule.

48. EC2 costs are high.

Answer:
Use Reserved Instances.
Explanation: Reduces long-term cost.

49. Track infrastructure changes.

Answer:
Use CloudFormation.
Explanation: Infrastructure as Code.

50. Centralized account management.

Answer:
Use AWS Organizations.
Explanation: Manage multiple accounts centrally.

51. Monitor application latency.

Answer:
Use AWS X-Ray.
Explanation: Traces requests.

52. Multi-region disaster recovery.

Answer:
Use Route 53 failover routing.
Explanation: Redirects traffic automatically.

53. Prevent data loss in DB.

Answer:
Enable automated backups.
Explanation: Allows point-in-time recovery.

54. Encrypt EBS volumes.

Answer:
Use KMS encryption.
Explanation: Secures data at rest.

55. EC2 patching automation.

Answer:
Use Systems Manager Patch Manager.
Explanation: Automates OS updates.

56. Run commands without SSH.

Answer:
Use Session Manager.
Explanation: Secure remote access.

57. Monitor hybrid environment.

Answer:
Use CloudWatch Agent.
Explanation: Collects custom metrics.

58. Restrict access by IP.

Answer:
Use Security Group rules.
Explanation: Controls network access.

59. Backup EC2 automatically.

Answer:
Use AWS Backup.
Explanation: Centralized backup service.

60. Ensure tagging compliance.

Answer:
Use Tag Policies.
Explanation: Enforces resource tagging.
