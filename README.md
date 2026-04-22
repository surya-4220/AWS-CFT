# ☁️ AWS CloudFormation — Hands-On Practice Templates

> A structured collection of CloudFormation (CFT) templates built from scratch while learning Infrastructure as Code on AWS. Covers everything from a basic EC2 stack to a full VPC with dynamic subnetting, conditions, mappings, pseudo parameters, and change sets.

---

## 👤 Author

**Surya Teja Bonala** — DevOps Engineer  
📧 suryateja.bonala@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/suryateja-bonala-2a9097216)  
🐙 [GitHub](https://github.com/surya-4220)

---

## 📁 Repository Structure

```
CFT/
├── CFT-EC2.yaml                        # Basic EC2 instance — first CFT
├── CFT-S3.yaml                         # S3 bucket with lifecycle + encryption
├── userdata-ec2.yaml                   # EC2 with UserData (Apache bootstrap)
├── CFT-Parameter.yaml                  # Parameters — AllowedValues, defaults
├── CFT-Mappings.yaml                   # Mappings — env-based instance sizing
├── Changesets.yaml                     # EC2 stack updated via Change Set
├── Changesets-aws-services.yaml        # S3 + SNS + SQS with versioned updates
├── Pseudo-parameters.yaml              # All 6 pseudo parameters demonstrated
├── CFT-VPC.yml                         # Full VPC — dynamic subnets, NAT, routes
└── Intrinsic-Conditions/
    ├── conditions.yaml                 # All 5 condition functions + nested !If
    └── Conditions.txt                  # Quick reference notes
```

---

## 🗺️ Learning Path

Templates are ordered by complexity. Work through them in sequence:

| # | File | Topic | Key Concepts |
|---|------|--------|-------------|
| 1 | `CFT-EC2.yaml` | First stack | Resource, Outputs, `!Ref`, `!GetAtt` |
| 2 | `CFT-S3.yaml` | S3 with policies | DeletionPolicy, lifecycle rules, encryption |
| 3 | `userdata-ec2.yaml` | Bootstrap scripts | `Fn::Base64`, `!Sub`, UserData |
| 4 | `CFT-Parameter.yaml` | User inputs | AllowedValues, ConstraintDescription |
| 5 | `CFT-Mappings.yaml` | Lookup tables | `!FindInMap`, multi-key maps |
| 6 | `Intrinsic-Conditions/conditions.yaml` | if/else logic | `!Equals`, `!Not`, `!And`, `!Or`, `!If`, `AWS::NoValue` |
| 7 | `Pseudo-parameters.yaml` | Built-in vars | All pseudo params, `AWS::NoValue` |
| 8 | `Changesets.yaml` | Safe updates | Change Set workflow, EBS config |
| 9 | `Changesets-aws-services.yaml` | Multi-resource updates | S3 + SNS + SQS, versioned tagging |
| 10 | `CFT-VPC.yml` | Full networking | `!Cidr`, `!GetAZs`, IGW, NAT GW, route tables |

---

## 📄 Template Summaries

### 1. `CFT-EC2.yaml` — Basic EC2 Instance
First CloudFormation template. Launches an EC2 instance in an existing subnet and security group, and exports the Instance ID and Public IP.

```yaml
Resources:
  EC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-05d2d839d4f73aafb
      InstanceType: t3.micro
      KeyName: firstkeypair
```

---

### 2. `CFT-S3.yaml` — S3 with Full Lifecycle Policy
Production-grade S3 bucket with versioning, AES256 encryption, block public access, and a three-tier lifecycle policy covering current versions, non-current versions, and incomplete multipart uploads.

**Lifecycle tiers:**
- Current: `STANDARD → STANDARD_IA (30d) → GLACIER (90d) → DEEP_ARCHIVE (180d) → Delete (365d)`
- Non-current: `STANDARD_IA (30d) → GLACIER (60d) → Delete (90d)`
- Multipart cleanup: abort after 7 days

---

### 3. `userdata-ec2.yaml` — EC2 with Apache Bootstrap
Demonstrates `Fn::Base64` + `!Sub` to run a bash script on first boot. Installs Apache2 and serves a custom HTML page.

```yaml
UserData:
  Fn::Base64:
    !Sub |
      #!/bin/bash
      sudo apt install apache2 -y
      sudo systemctl start apache2
      sudo echo "Hello from CFT" > /var/www/html/index.html
```

> **Note:** `!Base64` must wrap `!Sub` — Sub replaces variables first, then Base64 encodes the result.

---

### 4. `CFT-Parameter.yaml` — Parameters
Shows how to accept user input at deploy time with type validation and constraints.

```yaml
Parameters:
  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues: [t2.micro, t3.micro, t3a.micro]
    ConstraintDescription: must be a valid EC2 instance type.
```

---

### 5. `CFT-Mappings.yaml` — Mappings with !FindInMap
Uses two mapping tables (`Typemap` and `Keymap`) to automatically select instance type, instance name, and key pair based on the environment selected at deploy time.

```yaml
Mappings:
  Typemap:
    DEV:  { InstanceType: t3.micro,  name: DEV  }
    MOD:  { InstanceType: t3.small,  name: MOD  }
    PROD: { InstanceType: c7i-flex.large, name: PROD }

# Usage
InstanceType: !FindInMap [Typemap, !Ref Environment, InstanceType]
```

---

### 6. `Intrinsic-Conditions/conditions.yaml` — All Condition Functions
Comprehensive template covering every CFT condition function with a practical EC2 use case.

| Condition | Function | Evaluates to |
|-----------|----------|-------------|
| `IsProd` | `!Equals` | Is `Environment == prod`? |
| `IsDev` | `!Not` | Is it NOT prod? |
| `IsProdWithT3` | `!And` | Is it prod AND t3.micro? |
| `NeedsEncryption` | `!Or` | Is it prod OR in Mumbai? |
| Volume size | `!If` (nested) | prod+t3→20GB / prod+t2→15GB / dev→8GB |

---

### 7. `Pseudo-parameters.yaml` — All Built-in Variables
Demonstrates all 6 CloudFormation pseudo parameters in a real S3 template. Uses `AWS::NoValue` to conditionally skip versioning in dev.

```yaml
BucketName: !Sub '${Environment}-${AWS::Region}-${AWS::AccountId}-bucket'

VersioningConfiguration: !If
  - IsProd
  - Status: Enabled
  - !Ref AWS::NoValue       # property omitted entirely in dev
```

**All pseudo params output:**
`AWS::AccountId` · `AWS::Region` · `AWS::StackName` · `AWS::StackId` · `AWS::Partition` · `AWS::URLSuffix`

---

### 8. `Changesets.yaml` — EC2 Change Set Demo
Shows an EC2 stack updated safely using a Change Set. Changes from a baseline to v3.0 include:
- Added `BlockDeviceMappings` with gp3 root volume (20 GB)
- Added `CostCenter: DevOps` tag
- Bumped `Version` tag to `3.0`

**Change Set workflow:**
```bash
# 1. Create preview
aws cloudformation create-change-set \
  --stack-name my-stack \
  --template-body file://Changesets.yaml \
  --change-set-name v3-preview

# 2. Review (check for Replacement: True !)
aws cloudformation describe-change-set \
  --stack-name my-stack --change-set-name v3-preview

# 3. Apply after review
aws cloudformation execute-change-set \
  --stack-name my-stack --change-set-name v3-preview
```

---

### 9. `Changesets-aws-services.yaml` — Multi-Resource Change Set
Deploys S3 + SNS + SQS together in one stack with consistent environment-based naming and tagging. Designed to demonstrate Change Sets across multiple resource types simultaneously.

```yaml
BucketName: !Sub '${Environment}-${AWS::Region}-surya-bucket'
TopicName:  !Sub '${Environment}-${AWS::Region}-surya-topic'
QueueName:  !Sub '${Environment}-${AWS::Region}-surya-queue'
```

---

### 10. `CFT-VPC.yml` — Production VPC with Dynamic Subnetting

Full VPC stack with:
- 2 public subnets + 2 private subnets across 2 AZs
- Internet Gateway attached to VPC
- NAT Gateway (with Elastic IP) in public subnet for private outbound access
- Separate public and private route tables wired to correct subnets
- Dynamic CIDR calculation — no hardcoded subnet ranges

**Dynamic CIDR pattern:**
```yaml
# Automatically carves /24 subnets from the VPC CIDR
CidrBlock: !Select [ 0, !Cidr [ !GetAtt MyVPC.CidrBlock, 4, 8 ] ]
#           index 0 of 4 subnets, each /24 (8 host bits)
```

**Result with default VPC CIDR `172.16.0.0/16`:**

| Subnet | CIDR | AZ | Route |
|--------|------|----|-------|
| PublicSubnet1 | `172.16.0.0/24` | AZ1 | → IGW |
| PublicSubnet2 | `172.16.1.0/24` | AZ2 | → IGW |
| PrivateSubnet1 | `172.16.2.0/24` | AZ1 | → NAT GW |
| PrivateSubnet2 | `172.16.3.0/24` | AZ2 | → NAT GW |

---

## ⚡ Quick Deploy — CLI Commands

```bash
# Deploy any template
aws cloudformation create-stack \
  --stack-name my-stack \
  --template-body file://CFT-EC2.yaml \
  --region ap-south-1

# Deploy with parameters
aws cloudformation create-stack \
  --stack-name my-vpc \
  --template-body file://CFT-VPC.yml \
  --parameters ParameterKey=VpcCIDR,ParameterValue=10.0.0.0/16 \
               ParameterKey=Name,ParameterValue=MyVPC \
  --region ap-south-1

# Update a stack
aws cloudformation update-stack \
  --stack-name my-stack \
  --template-body file://updated.yaml

# Validate a template before deploying
aws cloudformation validate-template \
  --template-body file://CFT-VPC.yml

# Delete a stack
aws cloudformation delete-stack --stack-name my-stack
```

---

## 🧠 Key Concepts Cheat Sheet

### Intrinsic Functions

| Function | Purpose |
|----------|---------|
| `!Ref` | Returns parameter value or resource physical ID |
| `!GetAtt Resource.Attr` | Gets a specific attribute (ARN, DNS, IP) |
| `!Sub "text ${Var}"` | String substitution with variables |
| `!FindInMap [Map, Key1, Key2]` | Lookup value from Mappings section |
| `!Select [index, list]` | Pick one item from a list |
| `!Cidr [cidr, count, bits]` | Generate subnet CIDRs automatically |
| `!GetAZs ''` | List all AZs in current region |
| `!If [cond, A, B]` | Ternary — return A or B based on condition |
| `!ImportValue name` | Import exported output from another stack |
| `Fn::Base64` | Base64-encode a string (UserData) |

### Condition Functions

| Function | One-liner |
|----------|-----------|
| `!Equals [A, B]` | Are these two values the same? |
| `!Not [cond]` | Flip true→false, false→true |
| `!And [c1, c2]` | All conditions must be true |
| `!Or [c1, c2]` | Any one condition must be true |
| `!If [cond, A, B]` | If true return A, else return B |
| `!Ref AWS::NoValue` | Remove this property entirely |

### Pseudo Parameters (No Declaration Needed)

```yaml
${AWS::AccountId}   # 123456789012
${AWS::Region}      # ap-south-1
${AWS::StackName}   # my-stack-prod
${AWS::StackId}     # arn:aws:cloudformation:...
${AWS::Partition}   # aws
${AWS::URLSuffix}   # amazonaws.com
${AWS::NoValue}     # removes the property
```

---

## ⚠️ Common Gotchas

| Gotcha | Correct approach |
|--------|----------------|
| `!GetAtt` inside `!Sub ${}` | Use Form 2: `!Sub ["${Var}", {Var: !GetAtt X.Y}]` |
| `!Base64` and `!Sub` order | Always: `!Base64` wraps `!Sub` — never reverse |
| `!Cidr` returns a list | Always wrap with `!Select` to extract one CIDR |
| `!ImportValue` and stack deletion | Cannot delete exporting stack while imports exist |
| NAT Gateway placement | Must be in a **public** subnet — not private |
| EIP `DependsOn: AttachIGW` | EIP in VPC needs IGW attached before allocation |
| `DeletionPolicy` default | Default is **Delete** — always set `Retain` or `Snapshot` for databases |
| Change Set `Replacement: True` | Resource will be destroyed and recreated — data loss risk |

---

## 🔧 Prerequisites

- AWS CLI configured with appropriate IAM permissions
- An existing EC2 Key Pair (or update `KeyName` in templates)
- Existing Subnet ID and Security Group ID (or use the VPC template to create them)

---

## 📖 Further Reading

- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/cloudformation/)
- [CFN Intrinsic Functions Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html)
- [CFN Resource Types Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)
- [cfn-lint — Local Template Validator](https://github.com/aws-cloudformation/cfn-lint)

---

*Built while studying for AWS DevOps and Solutions Architect certifications.*
