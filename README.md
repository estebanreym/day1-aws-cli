# Day 1: AWS CLI, jq, and Linux Pipes

## What I Built
- I authenticated  AWS CLI v2 with IAM Identity Center (`PowerUserAccess` short-lived SSO session).
- Queried live AWS EC2 regions, then parsed the JSON response with `jq`, sorted in alphabetical ordery, and saved the inventory to `regions.txt`.
- Initialized a Git repository and published it via GitHub CLI (`gh`).

## Key Commands Used
- `aws sso login --profile dev-lab`
- `aws ec2 describe-regions --output json | jq -r '.Regions[].RegionName' | sort > regions.txt`
- `grep "us-" regions.txt`
