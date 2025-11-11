# Custom Bashrc file

## Prereqs:

- AWS CLI v2
- - CLI Profiles
- Git
- - Github Cli
- fzf
- Terraform
- - Terraform Docs

## Description

Custom Bash profile with the following prompt:
{awsprofile}{pythonvenv}@{parentfolder}/{currentfolder}[{gitbranch}]->$

## Functions and aliases

### aws

#### awsprofile

Interactive prompt to select between available AWS CLIv2 profiles.
I recommend using SSO profiles.

#### awsi

Runs "aws sts get-caller-identity"

#### ssmconnect [instance_name]

Connect to EC2 instances via AWS Systems Manager Session Manager.

**Usage:**
- `ssmconnect` - Browse all running instances with fzf selection
- `ssmconnect <instance_name>` - Connect to specific instance (prompts if multiple found)

**Features:**
- Interactive instance browser showing Instance ID, Name, Launch Time, AMI Name, and AMI ID
- Handles multiple instances with same name via fzf selection
- Direct connection for single instance matches

#### ssmportfwd [instance_name] [target_port] [local_port]

Set up port forwarding to EC2 instances via AWS Systems Manager.

**Usage:**
- `ssmportfwd` - Browse instances + prompt for ports
- `ssmportfwd <instance_name>` - Select instance + prompt for ports  
- `ssmportfwd <instance_name> <target_port>` - Prompt for local port only
- `ssmportfwd <instance_name> <target_port> <local_port>` - Direct connection

**Features:**
- Interactive instance selection with detailed information
- Smart port defaulting (local port defaults to target port)
- Port validation (ensures numeric input)
- Supports multiple instances with same name



### Git

#### gc

Runs the git_append custom function. Looks for Jira Ticket number at start of branch name and prepends it to your commit message. Example "gc -a "my message" gives commit message: "scp-1234/my message"

#### gswitch

Gets branches for the repository and lets you interactively select one to check out.

#### gpr

Create a github pull request from current branch.
Example "gpr target_branch pr_title"

### Terraform

#### tf

Alias for "terraform"

#### tfi

Runs "terraform init"

#### tfp

Runs "terraform plan"

#### tffmt

Runs "terraform fmt"

#### tfdoc

Injects Terraform Docs in README.md. Requires Terraform Docs to be installed.

#### tfa

Checks what your current AWS caller identity is and runs "terraform apply --auto-approve" if your caller identity is your allowed account ID. NB! Before use remember to update the AWS Account ID in the "tfa" function, line 37.
