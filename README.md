# Test Repository for Common Docker Image Pipeline Integrations (COD-6968)

This repository contains intentional security violations for testing Lacework Code Security across all scan types.

## Structure

- `iac/terraform/ec2/` — Terraform with IaC violations (unencrypted EBS, open SG, missing IMDSv2)
- `iac/cloudformation/` — CloudFormation with IaC violations (open SSH, missing monitoring)
- `iac/docker/nginx/` — Dockerfile with IaC violations (no HEALTHCHECK, no USER)
- `sca/python/` — Python with vulnerable dependencies (requests 2.3.0, sqlalchemy 1.2.3)
- `sast/python/` — Python with SAST vulnerabilities (CWE-78 OS command injection, CWE-328 weak hash)
- `secret/yaml/` — YAML with hardcoded secrets (API keys, tokens, private keys)
- `license/` — License compliance test data (GPL, AGPL, LGPL packages)
- `.lacework/codesec.yaml` — Scan configuration (all scan types enabled)

<!-- trigger test-scan-001 -->
