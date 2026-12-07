---
type: lab
provider: aws # aws | azure
tooling: [] # terraform | bicep | cloudformation | aws-cli | az-cli | python | bash
certs: []
services: []
status: in-progress # planned | in-progress | completed
created: {{date}}
cleaned_up: false
tags:
  - lab
---

# Lab XX: Title

## Objective
What you are building and proving in this lab.

## Architecture
- Services used:
- Diagram / Notes:

## Prerequisites
- CLI / tool versions:
- Region / Subscription / Profile:

## Steps & Commands

```bash
# Deploy / run commands
```

## Verification
How you confirmed it works (outputs, screenshots in `_assets/`, curl/CLI checks).

## Key Takeaways & Gotchas
-

## Cost & Cleanup Checklist
> [!WARNING] Always destroy cloud resources after finishing the lab to avoid ongoing charges.
- [ ] Destroy IaC stack / delete resource group (`terraform destroy` / `az group delete` / `aws cloudformation delete-stack`)
- [ ] Verify no orphaned billable resources remain in console (NAT Gateways, Public IPs, Load Balancers, Disks)
- [ ] Set `cleaned_up: true` in frontmatter
