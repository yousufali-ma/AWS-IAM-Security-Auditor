Automated AWS IAM Security Auditor (Python/Boto3)

Author: Yousuf Ali Shaik | AWS Cloud Support Engineer

Overview

Bridging my background in IT Compliance with Cloud Infrastructure, I developed this Python automation script to programmatically audit AWS Identity and Access Management (IAM) configurations.

What This Script Does

Support Engineers are frequently tasked with ensuring cloud environments remain secure and compliant. This script utilizes the AWS SDK for Python (Boto3) to interact directly with the AWS API:

Iterates through all IAM users in the AWS account.

Checks if Multi-Factor Authentication (MFA) is actively enabled for each user.

Identifies programmatic Access Keys that are older than 90 days (violating standard key-rotation policies).

Outputs a CSV report flagging high-risk accounts for the Security Operations team to remediate.

Skills Demonstrated: Python scripting, AWS Boto3 SDK, IAM Security Best Practices, Access Key Management, Programmatic API Interaction.
