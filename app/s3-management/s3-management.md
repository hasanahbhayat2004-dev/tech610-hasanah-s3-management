# Amazon S3 Management Using Python Boto3

## Aim

The aim of this task was to learn how to use the Python **boto3** package to interact with Amazon S3.

Instead of using AWS CLI commands, this task uses Python scripts to automate common S3 operations such as creating buckets, uploading files and deleting resources.

---

# Learning Objectives

By completing this task I learned how to:

- Install and configure Python on an EC2 instance
- Create a Python virtual environment
- Install the boto3 package
- Authenticate with AWS using AWS CLI credentials
- Use Python to manage Amazon S3 resources
- Automate common S3 tasks using simple Python scripts

---

# What is Boto3?

Boto3 is the AWS SDK (Software Development Kit) for Python.

It allows Python programs to communicate directly with AWS services instead of using AWS CLI commands.

With boto3, developers can automate cloud tasks such as:

- Creating S3 buckets
- Uploading files
- Downloading files
- Deleting objects
- Managing EC2 instances
- Working with databases and many other AWS services

---

# Prerequisites

Before starting I already had:

- An Ubuntu EC2 instance
- AWS CLI installed
- AWS Access Key ID
- AWS Secret Access Key
- AWS CLI configured using:

```bash
aws configure
```

This allows boto3 to automatically use the same AWS credentials stored by the AWS CLI.

---

# Step 1 - Check Python Installation

Commands:

```bash
python3 --version
pip3 --version
```

## Why?

These commands verify that Python and pip are installed before installing any Python packages.

---

# Step 2 - Create a Project Directory

Command:

```bash
mkdir s3-boto3
cd s3-boto3
```

## What this does

Creates a dedicated folder for the boto3 project and moves into it.

## Why?

Keeping project files organised makes them easier to manage and avoids mixing them with other work.

---

# Step 3 - Create a Python Virtual Environment

Command:

```bash
python3 -m venv .venv
```

## What this does

Creates an isolated Python environment inside the project.

## Why?

A virtual environment keeps project dependencies separate from the operating system's Python installation.

This is considered best practice when developing Python applications.

---

# Step 4 - Activate the Virtual Environment

Command:

```bash
source .venv/bin/activate
```

## What this does

Activates the virtual environment.

The terminal prompt changes to:

```text
(.venv)
```

## Why?

Once activated, any Python packages installed with pip are installed only inside this project.

---

# Step 5 - Install Boto3

Command:

```bash
pip install boto3
```

## What this does

Downloads and installs the AWS SDK for Python.

## Why?

Without boto3, Python cannot communicate with AWS services.

---

# Step 6 - Verify Installation

Command:

```bash
python -c "import boto3; print(boto3.__version__)"
```

## Why?

Confirms boto3 has been installed successfully.

---

# Step 7 - List S3 Buckets

File:

```text
list_buckets.py
```

Code:

```python
import boto3

s3 = boto3.client("s3")

response = s3.list_buckets()

for bucket in response["Buckets"]:
    print(bucket["Name"])
```

## What this script does

- Connects to Amazon S3
- Retrieves all buckets
- Prints each bucket name

## Why?

This verifies that Python can successfully communicate with AWS.

---

# Step 8 - Create an S3 Bucket

File:

```text
create_bucket.py
```

Code:

```python
import boto3

s3 = boto3.client("s3")

bucket_name = "tech610-hbhayat-test-boto3-20260714"

s3.create_bucket(
    Bucket=bucket_name,
    CreateBucketConfiguration={
        "LocationConstraint": "eu-west-1"
    }
)

print(f"Bucket '{bucket_name}' created successfully.")
```

## What this script does

Creates a new Amazon S3 bucket.

## Why?

A bucket must exist before files can be uploaded.

---

# Step 9 - Upload a File

File:

```text
upload_file.py
```

Code:

```python
import boto3

s3 = boto3.client("s3")

s3.upload_file(
    "test.txt",
    "tech610-hbhayat-test-boto3-20260714",
    "test.txt"
)

print("File uploaded successfully.")
```

## What this script does

Uploads a local file called `test.txt` into the S3 bucket.

## Why?

Objects must be uploaded before they can be stored in Amazon S3.

---

# Step 10 - Download a File

File:

```text
download_file.py
```

Code:

```python
import boto3

s3 = boto3.client("s3")

s3.download_file(
    "tech610-hbhayat-test-boto3-20260714",
    "test.txt",
    "downloaded_test.txt"
)

print("File downloaded successfully.")
```

## What this script does

Downloads the object from Amazon S3 back onto the EC2 instance.

## Why?

Demonstrates retrieving data from cloud storage.

---

# Step 11 - Delete a File

File:

```text
delete_file.py
```

Code:

```python
import boto3

s3 = boto3.client("s3")

s3.delete_object(
    Bucket="tech610-hbhayat-test-boto3-20260714",
    Key="test.txt"
)

print("File deleted successfully.")
```

## What this script does

Deletes the object stored inside the bucket.

## Why?

Objects that are no longer required should be removed to keep storage organised.

---

# Step 12 - Delete the Bucket

File:

```text
delete_bucket.py
```

Code:

```python
import boto3

s3 = boto3.client("s3")

s3.delete_bucket(
    Bucket="tech610-hbhayat-test-boto3-20260714"
)

print("Bucket deleted successfully.")
```

## What this script does

Deletes the empty S3 bucket.

## Why?

An empty bucket can safely be removed to clean up AWS resources.

---

# Project Structure

```
s3-boto3/
│
├── list_buckets.py
├── create_bucket.py
├── upload_file.py
├── download_file.py
├── delete_file.py
├── delete_bucket.py
├── test.txt
└── downloaded_test.txt
```

---

# Blockers Encountered

### 1. Virtual Environment Could Not Be Created

**Problem**

Ubuntu 24.04 did not have the `python3-venv` package installed.

**Solution**

Installed the required package:

```bash
sudo apt install python3-venv
```

---

### 2. Boto3 Would Not Install

**Problem**

Ubuntu prevented installing packages into the system Python.

**Solution**

Created and activated a Python virtual environment before running:

```bash
pip install boto3
```

---

### 3. IllegalLocationConstraintException

**Problem**

The bucket could not be created because the region configuration did not match.

**Solution**

Specified the correct region (`eu-west-1`) using:

```python
CreateBucketConfiguration={
    "LocationConstraint": "eu-west-1"
}
```

---

### 4. Bucket Name Already Needed to Be Unique

**Problem**

Amazon S3 bucket names must be globally unique.

**Solution**

Added a unique suffix to the bucket name.

---

### 5. Lost SSH Connection

**Problem**

After disconnecting from the EC2 instance, I accidentally tried reconnecting using the private IP address.

**Solution**

Reconnected using the instance's public IPv4 address and reactivated the virtual environment.

---

# Key Learning

Through this task I learned:

- How boto3 communicates with AWS.
- How boto3 uses AWS CLI credentials.
- The purpose of Python virtual environments.
- How to automate Amazon S3 tasks using Python.
- The difference between using AWS CLI commands and Python scripts.
- Why bucket names must be globally unique.
- Why AWS resources should be deleted after use to keep the environment clean.

---

# Reflection

This task showed how cloud infrastructure can be managed programmatically using Python rather than manually through the AWS Console or AWS CLI.

Although the Python scripts were simple, they demonstrated the core operations required to manage Amazon S3 resources and provided a good introduction to infrastructure automation using boto3.