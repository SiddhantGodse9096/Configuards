Configuards - Cloud Security Monitoring and Auto-Remediation System
An automated cloud security monitoring system that detects and safely fixes misconfigurations in AWS environments.

What is Configuards?
Configuards is a Cloud Security Monitoring and Auto-Remediation System that:

Detects security problems in AWS cloud resources
Shows them to the user with risk assessment
Asks permission before making any changes
Fixes them safely with automated remediation
Purpose
1️⃣ Detect Cloud Security Risks
Cloud environments often have mistakes like:

Public storage buckets
Open network ports
Over-permissive permissions
These mistakes can lead to data leaks or cyber attacks. Configuards scans the cloud to find these mistakes automatically.

2️⃣ Improve Cloud Security
Instead of checking everything manually, the system:

Scans resources automatically
Detects insecure configurations
Warns the user with detailed risk information
3️⃣ Provide Safe Auto-Fix
Configuards provides permission-based remediation:

Detects the problem
Explains the risk
Asks user permission
Applies the fix safely
Features
User Authentication (Signup/Login/Logout)
AWS Integration (Connect with AWS Access Keys)
Real-time Security Scanning
S3 Bucket public access detection
Security Group open port detection
EC2 unencrypted volume detection
Automated Remediation
Fix S3 public buckets
Close open security group ports
Dashboard with live security findings
Compliance Score calculation
Security Reports
User Profile Management
Change Password
Two-Factor Authentication Toggle
Feedback System
Installation
Install Python 3.8 or higher

Install dependencies:

pip install -r requirements.txt
AWS Setup
To use the scanning and remediation features:

Create AWS IAM User with programmatic access
Attach policies:
AmazonS3ReadOnlyAccess
AmazonEC2ReadOnlyAccess
IAMReadOnlyAccess
(For remediation) S3FullAccess, EC2FullAccess
Get Access Keys (Access Key ID and Secret Access Key)
Running the Application
Navigate to project directory:
cd configuards
Run the Flask application:
python app.py
Open browser:
http://127.0.0.1:5000
Usage
Step 1: Sign Up & Login
Create account with your details
Login to access dashboard
Step 2: Configure AWS Credentials
Go to Profile
Add your AWS Access Key and Secret Key
Select AWS Region
Save changes
Step 3: Scan Resources
Click Scan Resources on dashboard
System scans your AWS environment
Findings appear automatically
Step 4: View Findings
Go to Findings page
See all detected security issues
Review severity and risk details
Step 5: Fix Issues
Click Fix Issue button
Confirm the remediation
System applies the fix automatically
How It Works
Scanning Process
Connect to AWS using boto3 library
Scan Resources:
S3 buckets for public access
Security groups for open ports
EC2 instances for unencrypted volumes
Detect Issues and calculate risk
Log Findings in the dashboard
Remediation Process
User clicks Fix Issue
System asks for confirmation
Applies fix via AWS API:
S3: Enable public access block
Security Groups: Remove 0.0.0.0/0 rules
Confirms success and refreshes findings
Technologies Used
Backend: Flask (Python)
AWS SDK: Boto3
Frontend: HTML, CSS, JavaScript
Storage: JSON files (demo)
Simple Definition
Configuards is an automated cloud security monitoring system that detects and safely fixes misconfigurations in AWS environments.
