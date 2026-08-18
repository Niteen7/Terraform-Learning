# Terraform Fundamentals

## 1. Cloud Service Providers and Infrastructure as Code

### Cloud Service Providers

Some popular Cloud Service Providers (CSPs) are:

* AWS — Amazon Web Services
* GCP — Google Cloud Platform
* Azure — Microsoft Azure

When we want to create infrastructure in a cloud environment, we can create it manually through the cloud provider's console or automate the process using **Infrastructure as Code (IaC)** tools.

---

# 2. What is Infrastructure as Code (IaC)?

**IaC stands for Infrastructure as Code.**

Infrastructure as Code means creating and managing infrastructure by writing configuration/code instead of manually creating resources through the cloud provider's console.

For example, instead of manually creating an EC2 instance from the AWS Console, we can define the EC2 instance in a Terraform configuration file and allow Terraform to create it for us.

### Popular IaC Tools

| Cloud / Platform | IaC Tool                                          |
| ---------------- | ------------------------------------------------- |
| AWS              | CloudFormation                                    |
| Azure            | Azure Resource Manager (ARM) / Bicep              |
| GCP              | Google Cloud Deployment Manager / other IaC tools |
| Multi-cloud      | Terraform, OpenTofu, Pulumi                       |

Terraform and OpenTofu are commonly used when we want a consistent IaC approach across multiple cloud providers.

---

# 3. What is Terraform?

Terraform is an **Infrastructure as Code (IaC) tool** developed by **HashiCorp**.

Terraform allows us to define infrastructure using configuration files and then create, modify, and destroy that infrastructure automatically.

Terraform can be used with multiple cloud providers and services.

### Important Terraform Facts

* Terraform was created by **Mitchell Hashimoto**.
* Terraform was developed by **HashiCorp**.
* Terraform was initially released in **2014**.
* Terraform is primarily developed using the **Go programming language**.
* Terraform uses **HCL — HashiCorp Configuration Language**.
* Terraform configuration files normally use the `.tf` extension.
* Terraform was originally available as an open-source project.
* Terraform's licensing model later changed.
* **OpenTofu** is a community-driven fork of Terraform created after Terraform's licensing change.

---

# 4. HCL — HashiCorp Configuration Language

Terraform uses **HCL (HashiCorp Configuration Language)** to define infrastructure.

For example:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

The above configuration is written using HCL syntax.

Terraform processes `.tf` files according to HCL and Terraform's configuration language rules.

### Important

Terraform does **not** mandate a specific file structure.

For example, Terraform does not require us to have:

```text
main.tf
variables.tf
outputs.tf
```

These are conventions used to organize Terraform code.

We can give Terraform configuration files other names as long as they have the `.tf` extension and contain valid Terraform configuration.

---

# 5. Terraform File Extension

Terraform configuration files normally have the following extension:

```text
.tf
```

For example:

```text
main.tf
provider.tf
variables.tf
outputs.tf
version.tf
backend.tf
```

Terraform loads the `.tf` configuration files from the working directory.

---

# 6. Common Terraform Files

Terraform does not mandate these filenames, but organizations commonly use the following structure:

```text
terraform-project/
│
├── provider.tf
├── version.tf
├── main.tf
├── variables.tf
├── terraform.tfvars
├── outputs.tf
└── backend.tf
```

## provider.tf

Contains provider configuration.

Example:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

The provider acts as the plugin/interface that allows Terraform to communicate with AWS.

---

## version.tf

Usually contains Terraform and provider version requirements.

Example:

```hcl
terraform {
  required_version = ">= 1.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

The filename `version.tf` is only a convention.

Terraform does not give special meaning to the filename.

---

## main.tf

Usually contains the main resource definitions.

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}
```

---

## variables.tf

Used to declare input variables.

Example:

```hcl
variable "instance_type" {
  type    = string
  default = "t2.micro"
}
```

---

## terraform.tfvars

Usually contains values for variables.

Example:

```hcl
instance_type = "t2.micro"
```

Terraform automatically loads certain `.tfvars` files, including `terraform.tfvars`.

---

## outputs.tf

Usually contains output definitions.

Example:

```hcl
output "instance_id" {
  value = aws_instance.web.id
}
```

---

## backend.tf

May contain backend configuration.

Example:

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "terraform.tfstate"
    region = "us-east-1"
  }
}
```

`backend.tf` is also only a naming convention.

---

# 7. Terraform Does Not Mandate File Structure

This is an important concept.

Terraform does not care whether we write:

```text
main.tf
provider.tf
variables.tf
```

or:

```text
aws.tf
configuration.tf
network.tf
```

or even put the configuration into a single `.tf` file.

As long as the configuration follows Terraform/HCL syntax, Terraform can process it.

However, in real-time projects, we normally divide configuration into logical files because it makes the project:

* Easier to understand
* Easier to maintain
* Easier to troubleshoot
* Easier for teams to work with

Therefore:

> **File names are conventions, not Terraform requirements.**

---

# 8. Terraform Configuration — Blocks, Labels, and Arguments

Terraform configuration is primarily organized using **blocks, labels, and arguments**.

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}
```

## Block

The following is a block:

```hcl
resource "aws_instance" "web" {
}
```

`resource` is the block type.

---

## Labels

The values after the block type are labels.

In:

```hcl
resource "aws_instance" "web" {
}
```

We have:

```text
resource      -> block type
aws_instance  -> first label
web           -> second label
```

The number and meaning of labels depend on the block type.

For example:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

Here:

```text
provider -> block type
aws      -> provider block label
```

Labels are not universally fixed; they depend on the type of Terraform block being used.

---

# 9. Arguments

Everything we configure inside the `{ }` of a block is generally written as arguments or nested blocks.

Example:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

Here:

```text
region = "us-east-1"
```

is an argument.

Terraform arguments generally follow:

```text
key = value
```

Another example:

```hcl
resource "aws_instance" "web" {
  instance_type = "t2.micro"
}
```

Here:

```text
instance_type = "t2.micro"
```

is an argument.

---

# 10. Terraform Naming Convention

Terraform identifiers generally cannot contain spaces.

Incorrect:

```text
ec2 instance
instance type
```

Correct:

```text
ec2_instance
instance_type
```

Underscores are commonly used when separating words in Terraform identifiers.

---

# 11. Terraform Installation

Terraform can be installed using the official HashiCorp installation instructions.

Official installation documentation:

https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli

For Amazon Linux, one installation approach is:

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo
sudo dnf -y install terraform
```

Verify the installation:

```bash
terraform -v
```

Example:

```text
Terraform vX.X.X
```

> The exact Terraform version displayed depends on the version installed on the system.

---

# 12. Git and Terraform Are Different

Git is not automatically installed when Terraform is installed.

If Git is required, it must be installed separately.

Git is used for **version control**.

Terraform is used for **Infrastructure as Code**.

We can use both together.

For example:

```bash
mkdir terraform-project
cd terraform-project

git init
```

The above initializes the directory as a Git repository.

Similarly:

```bash
terraform init
```

initializes the Terraform working directory.

### Important Difference

```text
git init
```

initializes a Git repository.

```text
terraform init
```

initializes a Terraform working directory.

They perform completely different tasks.

---

# 13. Terraform Working Directory

Before working with Terraform, we normally create a dedicated directory for our Terraform configuration.

Example:

```bash
mkdir terraform-project
cd terraform-project
```

We can then create files such as:

```text
provider.tf
version.tf
main.tf
variables.tf
outputs.tf
```

After creating the configuration, we initialize the Terraform working directory:

```bash
terraform init
```

---

# 14. Terraform Architecture / Workflow

The basic Terraform workflow is:

```text
Terraform Configuration
        |
        v
terraform init
        |
        v
terraform validate
        |
        v
terraform fmt
        |
        v
terraform plan
        |
        v
terraform apply
        |
        v
Infrastructure
```

When infrastructure needs to be removed:

```text
terraform destroy
```

---

# 15. terraform init

The first important Terraform command is:

```bash
terraform init
```

The `terraform init` command initializes the Terraform working directory.

It performs several important tasks.

## 15.1 Initializes the Backend

Terraform initializes the configured backend.

The backend is responsible for storing Terraform state.

If no custom backend is configured, Terraform uses the **local backend** by default.

---

## 15.2 Identifies Required Providers

Terraform reads the configuration and determines which providers are required.

For example:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

Terraform identifies that the AWS provider is required.

---

## 15.3 Finds the Required Provider Version

Terraform determines an appropriate provider version based on:

* Version constraints
* Existing dependency selections
* The dependency lock file
* Available provider versions

---

## 15.4 Downloads the Provider

Terraform downloads the required provider plugin.

For AWS:

```text
hashicorp/aws
```

The AWS provider allows Terraform to communicate with AWS and manage AWS resources.

---

## 15.5 Creates or Updates terraform.lock.hcl

Terraform normally creates or updates:

```text
terraform.lock.hcl
```

This file records selected provider versions and checksums.

---

# 16. Terraform Provider

A provider is a plugin that allows Terraform to communicate with a particular cloud platform, service, or API.

For AWS:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

The AWS provider allows Terraform to communicate with AWS.

For example, Terraform can use the AWS provider to manage:

* EC2
* VPC
* S3
* IAM
* RDS
* Security Groups
* Load Balancers
* And many other AWS resources

---

# 17. AWS Region

When using the AWS provider:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

the region specified in the provider configuration becomes the default region for resources using that provider configuration.

For example:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

Resources can therefore be created in `us-east-1` unless another applicable provider configuration is explicitly used.

Terraform can work with:

* A single AWS region
* Multiple AWS regions
* A single AWS account
* Multiple AWS accounts

This can be achieved through appropriate provider configurations, aliases, credentials, and Terraform configuration.

---

# 18. Terraform Providers and Versions

Terraform provider versions are different from Terraform resource versions.

For example:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

Here:

```text
hashicorp/aws
```

is the AWS provider.

The version:

```text
~> 6.0
```

is a provider version constraint.

It is **not** the version of an EC2 instance, S3 bucket, VPC, or other AWS resource.

---

# 19. Terraform CLI Version

We can also specify the Terraform CLI version requirement:

```hcl
terraform {
  required_version = ">= 1.0.0"
}
```

This is a Terraform CLI version constraint.

For example:

```text
required_version
```

controls the Terraform CLI version.

Whereas:

```text
required_providers
```

controls provider requirements.

---

# 20. Does Terraform Always Install the Latest Provider?

We should not assume that Terraform will always use the latest provider version.

Terraform selects a provider version based on the configured version constraints, dependency selections, and lock file.

For example:

```hcl
version = "~> 6.0"
```

places a constraint on the AWS provider version.

The dependency lock file:

```text
terraform.lock.hcl
```

also records the selected provider version and checksums.

Therefore, version constraints and the lock file help maintain consistent provider versions across Terraform runs.

---

# 21. terraform validate

The command:

```bash
terraform validate
```

checks whether the Terraform configuration is:

* Syntactically valid
* Internally consistent

For example, if there is an invalid Terraform configuration, Terraform displays an appropriate error message.

`terraform validate` is not mandatory to run every time, but it is recommended as part of a normal Terraform workflow.

Example:

```bash
terraform validate
```

Successful validation generally produces:

```text
Success! The configuration is valid.
```

---

# 22. terraform fmt

The command:

```bash
terraform fmt
```

formats Terraform configuration files according to Terraform's standard formatting conventions.

It helps make Terraform configuration:

* Clean
* Consistent
* Readable

Example:

```bash
terraform fmt
```

We can also format all files recursively:

```bash
terraform fmt -recursive
```

---

# 23. terraform plan

The command:

```bash
terraform plan
```

creates an **execution plan**.

Terraform analyzes the configuration, state, and current infrastructure information to determine the changes it intends to make.

The plan can show resources that Terraform intends to:

```text
Create
Modify
Destroy
```

For example:

```text
+ create
~ update
- destroy
```

### Important

`terraform plan` does **not** normally create the infrastructure.

It shows what Terraform intends to do.

This allows us to review the expected changes before applying them.

---

# 24. terraform apply

The command:

```bash
terraform apply
```

applies the Terraform configuration and performs the required infrastructure changes.

Terraform may:

* Create resources
* Modify resources
* Destroy resources

Example:

```bash
terraform apply
```

Terraform displays the proposed changes and normally asks for confirmation before proceeding.

We can automatically approve the operation using:

```bash
terraform apply --auto-approve
```

### Important

`--auto-approve` skips the interactive approval prompt.

Therefore, it should be used carefully, especially in production environments.

---

# 25. terraform destroy

The command:

```bash
terraform destroy
```

destroys resources managed by the current Terraform configuration/state.

Example:

```bash
terraform destroy
```

This command should be used carefully because it can remove infrastructure.

In production environments, blindly running:

```bash
terraform destroy
```

can have serious consequences.

---

# 26. What Happens to the State File After terraform destroy?

Running:

```bash
terraform destroy
```

does **not** mean that the `terraform.tfstate` file itself is automatically deleted.

Terraform destroys the managed resources and updates the state.

After all resources have been destroyed, the state can contain little or no managed resource information.

For example, the state file may still exist:

```text
terraform.tfstate
```

even though the resources previously managed by Terraform have been destroyed.

---

# 27. terraform.lock.hcl

After running:

```bash
terraform init
```

Terraform normally creates:

```text
terraform.lock.hcl
```

The dependency lock file contains information about selected provider versions and checksums.

For example, if we use:

```text
hashicorp/aws
```

the lock file records information about the selected AWS provider version and its checksums.

We can inspect the file using:

```bash
ls -al
```

and:

```bash
cat terraform.lock.hcl
```

### Important

`terraform.lock.hcl` is normally managed by Terraform.

Unlike `terraform.tfstate`, the lock file is commonly committed to version control so that teams can use consistent provider selections.

---

# 28. .terraform Directory

The:

```text
.terraform/
```

directory is normally created when we run:

```bash
terraform init
```

It is not created simply because Terraform has been installed.

The directory contains Terraform's local working data for the current configuration, such as provider plugins and module-related data depending on the configuration and Terraform version.

Example:

```text
.terraform/
```

### Important

We should not manually modify the contents of the `.terraform` directory.

Terraform manages this directory as part of the initialization process.

---

# 29. Important Terraform Files and Directories

| File / Directory     | Purpose                                   |
| -------------------- | ----------------------------------------- |
| `.tf` files          | Terraform configuration                   |
| `provider.tf`        | Provider configuration                    |
| `version.tf`         | Terraform/provider version constraints    |
| `main.tf`            | Main resource definitions                 |
| `variables.tf`       | Input variable declarations               |
| `terraform.tfvars`   | Variable values                           |
| `outputs.tf`         | Output definitions                        |
| `backend.tf`         | Backend configuration                     |
| `terraform.lock.hcl` | Provider version selections and checksums |
| `terraform.tfstate`  | Terraform state information               |
| `.terraform/`        | Terraform local working data              |

---

# 30. terraform.tfstate

One of the most important concepts in Terraform is the **state file**.

By default, Terraform stores state in:

```text
terraform.tfstate
```

in the current working directory.

The state contains information Terraform uses to keep track of resources managed by Terraform.

It can contain information such as:

* Resource IDs
* Resource attributes
* Relationships between resources
* Provider information
* Other data required to manage the infrastructure

---

# 31. Purpose of the Terraform State File

The state file allows Terraform to keep track of infrastructure.

For example, suppose we create:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}
```

Terraform creates the EC2 instance.

Terraform then records information about the resource in the state.

Conceptually:

```text
Terraform Configuration
        |
        v
Terraform State
        |
        v
Actual Infrastructure
```

Terraform uses this information during subsequent operations to determine what needs to be changed.

---

# 32. Terraform State and Infrastructure Changes

Terraform uses several sources of information when determining infrastructure changes, including:

* Terraform configuration
* Terraform state
* Information obtained from the provider about actual infrastructure

Terraform compares the desired configuration with the known state and actual infrastructure information to determine the actions required.

For example:

```text
Configuration
     +
State
     +
Actual Infrastructure
     |
     v
Terraform determines required changes
```

This is why the state file is extremely important.

---

# 33. Local State

By default, Terraform uses a local backend.

The state file is therefore stored locally:

```text
terraform.tfstate
```

Example:

```text
terraform-project/
├── main.tf
├── provider.tf
├── terraform.tfstate
└── terraform.lock.hcl
```

This is called a **local state file**.

---

# 34. Remote State

In real-time environments, multiple engineers may work on the same infrastructure.

For example:

```text
Developer 1
Developer 2
Developer 3
DevOps Engineer
       |
       v
 Shared Terraform State
       |
       v
Infrastructure
```

If every engineer maintains a separate local state file, Terraform state can become inconsistent and team collaboration becomes difficult.

Therefore, teams commonly use a **remote backend** so that Terraform state is stored in a shared location.

Examples include:

* Amazon S3
* Azure Blob Storage
* Google Cloud Storage
* HCP Terraform / Terraform Cloud and other supported remote backends

The appropriate backend depends on the cloud platform and architecture.

---

# 35. Why Remote State Is Important

Suppose three team members are working on the same AWS project:

```text
Engineer A
Engineer B
Engineer C
```

All of them need to work with the same infrastructure state.

If the state is stored locally on Engineer A's laptop:

```text
Engineer A
    |
    v
local terraform.tfstate
```

Engineer B and Engineer C do not automatically have the same state.

A shared remote backend allows the team to work with a common state.

---

# 36. State File Must Be Protected

The Terraform state file is important and may contain sensitive information depending on the resources and provider.

Therefore:

* Do not casually delete it.
* Do not manually edit it.
* Protect access to it.
* Use an appropriate remote backend for team environments.
* Use state locking where supported/configured.
* Follow organizational security policies.

### Important

The statement:

> "Never delete the state file."

is useful as a learning rule, but more precisely:

> **Do not arbitrarily delete or modify Terraform state. If state must be removed, migrated, or changed, use the appropriate Terraform state/backend operations.**

---

# 37. Never Manually Edit terraform.tfstate

The state file is machine-generated and stored in JSON format.

We should not manually edit:

```text
terraform.tfstate
```

If we need to modify Terraform state, we should use appropriate Terraform commands.

For example:

```bash
terraform state list
terraform state show <resource_name>
terraform state rm <resource_name>
terraform state mv <old_resource_name> <new_resource_name>
```

Directly modifying the JSON state can cause Terraform to lose track of resources or incorrectly represent the infrastructure.

---

# 38. terraform state list

To list the resources currently tracked in Terraform state:

```bash
terraform state list
```

Example:

```text
aws_instance.web
aws_security_group.web
aws_vpc.main
```

This command lists resource addresses known to the current Terraform state.

---

# 39. terraform state show

To view the state information for a particular resource:

```bash
terraform state show <resource_name>
```

Example:

```bash
terraform state show aws_instance.web
```

This displays the state information Terraform has for that resource.

---

# 40. terraform state rm

The command:

```bash
terraform state rm <resource_name>
```

removes a resource from Terraform state.

For example:

```bash
terraform state rm aws_instance.web
```

### Important

`terraform state rm` removes the resource from Terraform's state.

It does **not** normally destroy the actual cloud resource.

This is different from:

```bash
terraform destroy
```

which is used to destroy infrastructure resources managed by Terraform.

---

# 41. terraform state mv

The command:

```bash
terraform state mv <old_resource_name> <new_resource_name>
```

moves/renames a resource address in the Terraform state.

Example:

```bash
terraform state mv aws_instance.web aws_instance.application
```

This can be useful when reorganizing or renaming Terraform resources while preserving the relationship between the state and the existing infrastructure.

---

# 42. Terraform State — Important Commands

```bash
terraform state list
```

Lists resources in state.

```bash
terraform state show <resource_name>
```

Shows state information for a resource.

```bash
terraform state rm <resource_name>
```

Removes a resource from Terraform state without directly destroying the infrastructure.

```bash
terraform state mv <old_resource_name> <new_resource_name>
```

Moves a resource address within Terraform state.

---

# 43. Backend Configuration

A Terraform backend defines how Terraform stores and accesses state.

For example, a backend can be configured using:

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "terraform.tfstate"
    region = "us-east-1"
  }
}
```

### Important

`backend.tf` does not automatically track every change made through the cloud console.

The backend is responsible for Terraform state storage/access.

Resource drift detection is a separate concept.

---

# 44. Configuration Drift

Terraform-managed infrastructure should generally be changed through Terraform configuration rather than manually through the cloud provider console.

For example:

```text
Terraform Configuration
        |
        v
Terraform
        |
        v
AWS Infrastructure
```

If someone manually changes the infrastructure through the AWS Console:

```text
AWS Console
     |
     v
AWS Infrastructure
```

the actual infrastructure may no longer match the Terraform configuration.

This is commonly called **configuration drift**.

During a subsequent Terraform operation, Terraform can detect differences between the desired configuration, state, and actual infrastructure information.

---

# 45. Recommended Way to Manage Terraform Resources

If a resource is managed by Terraform, the preferred approach is:

```text
Modify Terraform Configuration
          |
          v
terraform plan
          |
          v
Review Changes
          |
          v
terraform apply
```

Instead of:

```text
Terraform-managed resource
          |
          v
Manually change from Cloud Console
```

Manual changes may be necessary for certain operational situations, but those changes should be properly incorporated into the Terraform workflow when appropriate.

---

# 46. AMI ID

When creating an EC2 instance, we generally need an **AMI ID**.

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}
```

The AMI ID identifies the Amazon Machine Image used to launch the instance.

---

# 47. AMI IDs Are Region-Specific

AMI IDs are generally specific to the AWS region.

For example:

```text
Region: us-east-1
AMI: ami-xxxxxxxx
```

The AMI ID available in:

```text
us-east-1
```

may be different from the AMI ID for the same operating system in:

```text
ap-south-1
```

Therefore, when creating an EC2 instance, we need to make sure that the AMI:

* Exists in the target region
* Is compatible with the desired operating system
* Is appropriate for the architecture/type of instance being used

Examples of operating systems include:

* Amazon Linux
* Ubuntu
* RHEL
* Windows Server

---

# 48. AWS Key Pair and EC2

If we want to connect to an EC2 instance using SSH, we may need an existing AWS EC2 key pair.

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
  key_name      = "my-key-pair"
}
```

Here:

```text
key_name = "my-key-pair"
```

refers to the **key pair name registered in AWS**.

---

# 49. key_name vs .pem / .ppk

This is an important distinction.

Terraform does not automatically detect an SSH private key merely because a `.pem` or `.ppk` file exists on the system.

For example:

```text
my-key.pem
```

is a private key file.

But:

```hcl
key_name = "my-key-pair"
```

refers to the name of the key pair registered with AWS.

Conceptually:

```text
AWS Key Pair
     |
     +---- Key Pair Name
     |       "my-key-pair"
     |
     +---- Private Key
             my-key.pem
```

The private key is used by the user/client to authenticate when connecting to the instance.

Terraform's `key_name` tells AWS which existing EC2 key pair should be associated with the instance.

---

# 50. Terraform in Organizations

We can write Terraform configuration using:

* VS Code
* Vim
* Nano
* Other text editors
* Approved development environments

However, organizations may have policies that restrict the use of third-party tools or applications for infrastructure-related activities.

In such environments, teams may use:

* Dedicated servers
* Bastion/jump environments
* Approved development machines
* CI/CD systems
* Cloud-based development environments
* Other organization-approved infrastructure

The purpose is to provide better:

* Security
* Access control
* Consistency
* Auditing
* Operational control

for infrastructure management.

---

# 51. Complete Terraform Workflow

A typical Terraform workflow looks like this:

## Step 1 — Create Directory

```bash
mkdir terraform-project
cd terraform-project
```

## Step 2 — Create Terraform Configuration

For example:

```text
provider.tf
version.tf
main.tf
variables.tf
terraform.tfvars
outputs.tf
```

## Step 3 — Initialize Terraform

```bash
terraform init
```

This initializes the backend and downloads the required provider plugins.

## Step 4 — Format Configuration

```bash
terraform fmt
```

## Step 5 — Validate Configuration

```bash
terraform validate
```

## Step 6 — Review Execution Plan

```bash
terraform plan
```

## Step 7 — Apply Configuration

```bash
terraform apply
```

or:

```bash
terraform apply --auto-approve
```

## Step 8 — Verify State

```bash
terraform state list
```

## Step 9 — Inspect a Resource

```bash
terraform state show <resource_name>
```

## Step 10 — Destroy When Required

```bash
terraform destroy
```

Use this carefully because it can destroy infrastructure managed by the configuration/state.

---

# 52. Terraform Project Example

A simple Terraform project can look like:

```text
terraform-project/
│
├── provider.tf
├── version.tf
├── main.tf
├── variables.tf
├── terraform.tfvars
├── outputs.tf
├── backend.tf
│
├── .terraform/
├── .terraform.lock.hcl
└── terraform.tfstate
```

Not every project needs every file.

For example:

```text
backend.tf
```

is only required when we want to define backend configuration in a separate file.

Likewise:

```text
variables.tf
```

is not mandatory if the project does not use input variables.

---

# 53. Important Difference Between Terraform Files

## Configuration Files

These are files that we normally write and maintain:

```text
*.tf
*.tfvars
```

Examples:

```text
main.tf
provider.tf
variables.tf
outputs.tf
terraform.tfvars
backend.tf
```

## Terraform-Generated Files

Terraform creates/manages files and directories such as:

```text
.terraform/
terraform.lock.hcl
terraform.tfstate
```

These have different purposes.

---

# 54. terraform.tfstate vs terraform.lock.hcl

This distinction is extremely important.

| File                 | Purpose                                          |
| -------------------- | ------------------------------------------------ |
| `terraform.tfstate`  | Stores Terraform state information               |
| `terraform.lock.hcl` | Records selected provider versions and checksums |

### terraform.tfstate

Used to track infrastructure managed by Terraform.

### terraform.lock.hcl

Used to lock provider dependency selections and verify provider packages using checksums.

Do not confuse these two files.

---

# 55. .terraform vs terraform.tfstate

Another important distinction:

### `.terraform/`

Contains Terraform's local working data, such as provider plugins and module-related data.

### `terraform.tfstate`

Contains Terraform's state information about managed infrastructure.

Conceptually:

```text
.terraform/
    |
    +-- Terraform working data
    +-- Provider plugins
    +-- Module-related data

terraform.tfstate
    |
    +-- Infrastructure state
    +-- Resource information
    +-- Resource IDs/attributes
```

---

# 56. Why terraform init Comes First

Suppose we have:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

and:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}
```

If we immediately run:

```bash
terraform plan
```

before initialization, Terraform may report that the required dependency/provider needs to be initialized.

Terraform needs to initialize the working directory and required dependencies first.

Therefore, the normal sequence is:

```bash
terraform init
terraform validate
terraform fmt
terraform plan
terraform apply
```

---

# 57. What Happens During terraform init?

The simplified process is:

```text
terraform init
      |
      +--> Initialize backend
      |
      +--> Read configuration
      |
      +--> Identify required providers
      |
      +--> Determine provider versions
      |
      +--> Download providers
      |
      +--> Create/update terraform.lock.hcl
      |
      v
Terraform working directory initialized
```

After successful initialization, we can use commands such as:

```bash
terraform validate
terraform plan
terraform apply
```

as required.

---

# 58. Checking Terraform Files After Initialization

We can use:

```bash
ls -al
```

to display files and directories, including hidden files.

After:

```bash
terraform init
```

we may see:

```text
.terraform/
.terraform.lock.hcl
```

along with our Terraform configuration files.

We can inspect the lock file using:

```bash
cat terraform.lock.hcl
```

---

# 59. Terraform State and Resource Lifecycle

Suppose we create an EC2 instance:

```text
terraform apply
       |
       v
AWS EC2 Instance Created
       |
       v
Terraform records state
       |
       v
terraform.tfstate
```

Later, if the configuration changes:

```text
Terraform Configuration
        |
        v
terraform plan
        |
        v
Compare desired configuration,
state, and actual infrastructure
        |
        v
Determine required action
```

Terraform may then:

```text
Create
Update
Replace
Destroy
```

resources depending on the configuration and provider behavior.

---

# 60. How Terraform Knows What to Manage

Terraform uses the state to maintain a record of resources it manages.

For example:

```bash
terraform state list
```

may show:

```text
aws_instance.web
aws_security_group.web
```

Terraform uses these resource addresses and the associated state information as part of its infrastructure management process.

Therefore, the state is a critical part of Terraform.

---

# 61. Local State vs Remote State

## Local State

```text
Terraform
   |
   v
Local Machine
   |
   v
terraform.tfstate
```

Advantages:

* Simple
* Easy to start
* No remote backend required

Disadvantages:

* Difficult for teams
* State is tied to a local environment
* Requires careful handling and backup
* Collaboration is harder

---

## Remote State

```text
Engineer A \
Engineer B  \
Engineer C   ---> Remote Backend ---> Shared State
Engineer D  /
```

Advantages:

* Shared state
* Better team collaboration
* Centralized state management
* Can support state locking depending on the backend/configuration

Examples of remote state locations include:

```text
Amazon S3
Azure Blob Storage
Google Cloud Storage
HCP Terraform
```

The exact backend should be selected according to the project's architecture and organizational requirements.

---

# 62. Terraform Destroy — Important Warning

The command:

```bash
terraform destroy
```

should be used carefully.

If the Terraform configuration/state manages multiple resources, `terraform destroy` can destroy those managed resources.

For example:

```text
VPC
 |
 +-- Subnets
 +-- Security Groups
 +-- EC2
 +-- Load Balancer
```

If all these resources are managed by the same Terraform configuration/state, a destroy operation can affect the entire managed environment.

Therefore:

> Always review the Terraform plan and understand the environment before running destructive Terraform operations.

---

# 63. Key Terraform Commands — Quick Reference

| Command                           | Purpose                                     |
| --------------------------------- | ------------------------------------------- |
| `terraform init`                  | Initializes the Terraform working directory |
| `terraform validate`              | Validates Terraform configuration           |
| `terraform fmt`                   | Formats Terraform configuration             |
| `terraform plan`                  | Creates an execution plan                   |
| `terraform apply`                 | Applies the configuration                   |
| `terraform apply --auto-approve`  | Applies without interactive approval        |
| `terraform destroy`               | Destroys managed infrastructure             |
| `terraform state list`            | Lists resources in state                    |
| `terraform state show <resource>` | Shows state information for a resource      |
| `terraform state rm <resource>`   | Removes a resource from state               |
| `terraform state mv <old> <new>`  | Moves a resource address in state           |
| `terraform -v`                    | Displays the Terraform version              |

---

# 64. Important Terraform Concepts to Remember

## 1. Terraform is an IaC Tool

Terraform allows us to create and manage infrastructure using configuration rather than manually creating resources.

## 2. Terraform Uses HCL

Terraform configuration is written using:

```text
HCL — HashiCorp Configuration Language
```

## 3. Terraform Files Usually Use `.tf`

Example:

```text
main.tf
provider.tf
variables.tf
```

## 4. File Names Are Not Mandatory

Terraform does not require files to be named:

```text
main.tf
variables.tf
outputs.tf
```

These are conventions.

## 5. Providers Connect Terraform to Platforms

For AWS:

```text
hashicorp/aws
```

is the AWS provider.

## 6. `terraform init` Comes First

Before planning or applying a new Terraform configuration, initialize the working directory:

```bash
terraform init
```

## 7. `terraform plan` Does Not Normally Create Resources

It creates an execution plan showing intended changes.

## 8. `terraform apply` Performs the Changes

```bash
terraform apply
```

creates/modifies/destroys resources according to the configuration and plan.

## 9. State Is Critical

Terraform uses state information to track managed infrastructure.

## 10. Don't Manually Edit State

Do not manually modify:

```text
terraform.tfstate
```

Use Terraform state commands when state manipulation is required.

## 11. Remote State Is Common in Team Environments

Teams commonly use remote backends so that multiple engineers can work with shared Terraform state.

## 12. Don't Manually Modify Terraform-Managed Resources Without a Plan

Manual cloud-console changes can cause configuration drift.

## 13. `terraform.lock.hcl` Is Different From `terraform.tfstate`

```text
terraform.lock.hcl
    -> provider versions and checksums

terraform.tfstate
    -> infrastructure state
```

## 14. `.terraform/` Is Terraform Working Data

It is created during initialization and should generally not be manually modified.

---

# 65. End-to-End Mental Model

The complete Terraform concept can be understood as:

```text
                  Terraform Configuration
                           |
                           |
                           v
                    ┌──────────────┐
                    │  HCL / .tf   │
                    │    Files     │
                    └──────┬───────┘
                           |
                           v
                    terraform init
                           |
              ┌────────────┼────────────┐
              v            v            v
          Backend      Providers    Lock File
              |            |            |
              └────────────┼────────────┘
                           |
                           v
                  terraform validate
                           |
                           v
                     terraform fmt
                           |
                           v
                    terraform plan
                           |
                           v
                    Review Changes
                           |
                           v
                    terraform apply
                           |
                           v
                 Cloud Infrastructure
                           |
                           v
                  Terraform State
                           |
                           v
                   terraform.tfstate
```

When changes are required:

```text
Change Terraform Configuration
            |
            v
     terraform plan
            |
            v
       Review Changes
            |
            v
      terraform apply
            |
            v
    Infrastructure Updated
```

When resources need to be removed:

```text
terraform destroy
        |
        v
Managed Infrastructure Destroyed
        |
        v
Terraform State Updated
```

---

# 66. Final Revision Notes

### Terraform

```text
Infrastructure as Code
        |
        v
     Terraform
        |
        +---- Developed by HashiCorp
        |
        +---- Created by Mitchell Hashimoto
        |
        +---- Written primarily in Go
        |
        +---- Uses HCL
        |
        +---- Configuration files use .tf
```

### Terraform Initialization

```bash
terraform init
```

Initializes:

* Backend
* Providers
* Dependencies
* Lock file

### Terraform Validation

```bash
terraform validate
```

Checks configuration syntax and internal consistency.

### Terraform Formatting

```bash
terraform fmt
```

Formats Terraform files.

### Terraform Planning

```bash
terraform plan
```

Shows the changes Terraform intends to make.

### Terraform Apply

```bash
terraform apply
```

Applies the configuration and manages infrastructure.

### Terraform State

```text
terraform.tfstate
```

Tracks Terraform-managed infrastructure state.

### Provider Lock File

```text
terraform.lock.hcl
```

Records selected provider versions and checksums.

### Terraform Working Directory

```text
.terraform/
```

Contains Terraform's local working data.


### State Commands

```bash
terraform state list
terraform state show <resource_name>
terraform state rm <resource_name>
terraform state mv <old_resource_name> <new_resource_name>
```

### Destroy

```bash
terraform destroy
```

Destroys resources managed by the current Terraform configuration/state and should always be used carefully.

---

# 67. One-Line Summary

> **Terraform is an Infrastructure as Code tool that uses HCL configuration files to define infrastructure, providers to communicate with cloud platforms, state to track managed resources, and commands such as `init`, `validate`, `fmt`, `plan`, `apply`, and `destroy` to manage the infrastructure lifecycle.**
