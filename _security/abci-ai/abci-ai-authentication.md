---
anonymous_access: false
api_key_in: []
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ABCI (AI Bridging Cloud Infrastructure) Authentication
name_suffix: Authentication
oauth_flows: []
overview: ABCI (AI Bridging Cloud Infrastructure) secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ABCI (AI Bridging Cloud Infrastructure)
provider_slug: abci-ai
scheme_count: 2
schemes:
- in: header
  issued_by: ABCI User Portal (https://portal.v3.abci.ai/)
  name: aws-sigv4
  scheme: AWS Signature Version 4 (access key ID + secret access key)
  scope: per Cloud Storage Account Directory; at most 10 accounts per group per user, one access key per account
  source: https://docs.abci.ai/v3/en/abci-cloudstorage/cs-account/
  type: apiKey
- in: query
  name: presigned-url
  scheme: S3 presigned URL (default 3600 seconds; maximum 7 days with SigV4)
  source: https://docs.abci.ai/v3/en/abci-cloudstorage/presigned-urls/
  type: apiKey
slug: abci-ai-authentication
source_filename: abci-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://docs.abci.ai/v3/en/abci-cloudstorage/cs-account/\ndocs: https://docs.abci.ai/v3/en/abci-cloudstorage/usage/\nsummary: ABCI Cloud Storage uses AWS-style access keys (access key ID + secret access key), one per Cloud Storage Account, issued/reissued in the ABCI User Portal; requests are signed with AWS Signature Version 4 (SigV2 also accepted for presigned URLs, not recommended). Region ap-northeast-1.\nschemes:\n- name: aws-sigv4\n  type: apiKey\n  scheme: AWS Signature Version 4 (access key ID + secret access key)\n  in: header\n  issued_by: ABCI User Portal (https://portal.v3.abci.ai/)\n  scope: per Cloud Storage Account Directory; at most 10 accounts per group per user, one access key per account\n  source: https://docs.abci.ai/v3/en/abci-cloudstorage/cs-account/\n- name: presigned-url\n  type: apiKey\n  in: query\n  scheme: S3 presigned URL (default 3600 seconds; maximum 7 days with SigV4)\n  source: https://docs.abci.ai/v3/en/abci-cloudstorage/presigned-urls/\n"
source_yaml_url: https://artifacts.apis.io/abci-ai/authentication/abci-ai-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- AI Infrastructure
- High Performance Computing
- GPU Compute
- Object Storage
- S3 Compatible
- Research Computing
- Japan
---
