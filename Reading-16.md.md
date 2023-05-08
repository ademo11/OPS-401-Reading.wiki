# What were the three commands used for the attack? Code for 3 commands used for the attack
## Get Credentials - First command when executed obtained security credentials known as ****-WAF-Role account (an IAM account) for an elevated role access AWS Web Application Firewall (WAF)
## List Buckets - Second command, when executed, used the security credentials *****-WAF-Role account to list files and folders (aka S3 buckets)
##  Download Files - Third command, when executed used the *****-WAF-Role account to download files that were accessible by the credentials

# What misconfiguration of AWS components allowed the attacker to access sensitive data?
## Identified and Exploited Misconfigured WAF
## Gain temporary credentials
##  Gain access to S3 buckets by calling AWS S3 list and Sync 

# What are two of the AWS Governance practices that could have prevented such attack? The following AWS governance practices would prevent such attacks:
## Review all access paths and permissions from human identities or non-human identities (e.g., ec2 machine) to data storages (e.g., S3 buckets). Use Cloud Infrastructure Entitlement Management (CIEM) solutions to automate the detection of over-privileged identities and over-exposed data. 
## AWS lists a few basics here https://aws.amazon.com/premiumsupport/knowledge-center/secure-	s3-resources/. Zscaler Workload Posture with Cloud Security Posture Management (CSPM) automates 100’s of these policies. It provides security and compliance views across all AWS, including verification of the use of version 2 of the EC2 Meta

# References
## <https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdfS>