# Changes

* [The Current State of Encryption](0.1) - Pare down the wording.
* [Cleanup](0.2#cleanup) - Cleanup this section so that it is more generic.
* [2.1 Create KMS Keys in Console](2.1) - Describe more of the "why" behind KMS.
* [2.2 Create a Customer-Managed CMK using AWS CloudFormation](2.2) - Attach the key to an AWS resource as an example.
* [3.1 AWS Encryption SDK](3.1) - Explain the use case for client-side encryption and the implications of managing the keys.
* [3.2 AWS Secrets Manager](3.2) - Need to get this example to work with RDS. Currently unable to connect to RDS database. Get the Python example. **High Effort**
* [4.1 AWS Certificate Manager and Amazon CloudFront in Console](4.1) - Document the manual steps for getting ACM and CloudFront to work.
* [4.2 Launch Encryption in Transit solution with AWS Certificate Manager and Amazon CloudFront](4.2) - Ensure the examples are working according to latest code.
* [5.1 Enable Encryption at rest for EBS, RDS, DynamoDB, and S3 in Console](5.1) - Walk through examples to ensure they still work.
* [5.2 Encryption at Rest with DynamoDB in CloudFormation](5.2) - Walk through examples to ensure they still work.
* [7.2 Provision a CloudTrail log and view the JSON payload](7.2) - Update the Athena example. **Medium Effort**
* [8.1 Manually create encryption prevention, detection and remediation workflow in Console](8.1) - Modify the S3 remediation example to use Lambda to enable encryption. **High Effort**
* [8.2 Deployment pipeline for encryption prevention, detection and remediation workflow](8.2) - Modify the S3 remediation example to use Lambda to enable encryption. **High Effort**