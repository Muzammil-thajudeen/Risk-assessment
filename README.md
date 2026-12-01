# Risk-assessment
# ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE

## OBJECTIVE

To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, assess their likelihood and impact, calculate risk levels, and recommend suitable security measures.

## REQUIREMENTS

- AWS Account
- Microsoft Azure Account
- Web Browser
- Internet Connection

## CLOUD SERVICES USED

- AWS – Amazon S3
- Microsoft Azure – Azure Blob Storage

## PART A – AWS S3 STORAGE ASSESSMENT

### Step 1: Access Amazon S3

1. Log in to the AWS Management Console.
2. Search for **S3** in the search bar.
3. Select **Amazon S3**.

### Step 2: Examine S3 Bucket Details

1. Open the **Buckets** section.
2. Select the bucket created in the previous experiment.
3. Examine the bucket overview.
4. Record the bucket name, AWS region, and number of objects.

**Observed Details:**

- Bucket Name: `amz-2008`
- AWS Region: `eu-North-1`
- Number of Objects: `0`
<img width="1917" height="932" alt="Screenshot 2026-12-01 085701" src="https://github.com/user-attachments/assets/8eb2ca72-b72c-4d43-94ed-53dda5cb52dc" />




### Step 3: Check Block Public Access

1. Open the selected S3 bucket.
2. Go to the **Permissions** tab.
3. Find the **Block public access** section.
4. Check whether all public access is blocked.

**Observed Configuration:**

- Block All Public Access: **ON**

<img width="1916" height="926" alt="Screenshot 2026-12-01 085755" src="https://github.com/user-attachments/assets/5586929e-e354-4ebc-8b8b-d12f429dc92d" />



### Step 4: Check Bucket Versioning

1. Open the **Properties** tab.
2. Find the **Bucket Versioning** section.
3. Check whether versioning is enabled or disabled.

**Observed Configuration:**

- Bucket Versioning: **Disabled**
- <img width="1917" height="932" alt="Screenshot 2026-12-01 085701" src="https://github.com/user-attachments/assets/297bef1d-5220-4c64-b6fd-383745114bf7" />


 ### Step 5: Check Default Encryption

1. Open the **Properties** tab.
2. Find the **Default encryption** section.
3. Check the encryption method used by the bucket.

**Observed Configuration:**

- Encryption Type: **SSE-S3**
- Encryption Status: **Enabled**
- Key Management: **Amazon S3 managed keys**

<img width="1917" height="932" alt="Screenshot 2026-12-01 085926" src="https://github.com/user-attachments/assets/a5aa2c74-95d0-4c09-8d51-e56aac930643" />



### Step 6: Check Bucket Policy

1. Open the **Permissions** tab.
2. Find the **Bucket policy** section.
3. Check whether a bucket policy is configured.

**Observed Configuration:**

- Bucket Policy: **No policy configured**

<img width="1917" height="925" alt="Screenshot 2026-12-01 090011" src="https://github.com/user-attachments/assets/8effba80-1885-4e22-8945-a0d684a1763d" />



### Step 7: Check Object Ownership and ACL

1. Open the **Permissions** tab.
2. Find the **Object Ownership** section.
3. Check the ownership setting and ACL status.

**Observed Configuration:**

- Object Ownership: **Bucket owner enforced**
- ACLs: **Disabled**

<img width="1916" height="930" alt="Screenshot 2026-12-01 090113" src="https://github.com/user-attachments/assets/a6843767-491d-4657-98d2-c8375e95a227" />



### Step 8: Check Server Access Logging

1. Open the **Properties** tab.
2. Find the **Server access logging** section.
3. Check whether logging is enabled or disabled.

**Observed Configuration:**

- Server Access Logging: **Disabled**

<img width="1917" height="935" alt="image" src="https://github.com/user-attachments/assets/621657ca-c057-450b-aa2a-749f02fd2eaf" />


## Result 
The storage assets in AWS S3  were identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the Likelihood × Impact method, and appropriate security mitigation measures were recommended.
