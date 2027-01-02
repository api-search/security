---
anonymous_access: false
api_key_in: []
api_specs:
- filename: k9security-io-openapi-generated.yml
  format: yaml
  label: k9 Security API
  slug: k9security-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/k9security-io/openapi/_ae-authored/k9security-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: k9 Security Authentication
name_suffix: Authentication
oauth_flows: []
overview: k9 Security declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: k9 Security
provider_slug: k9security-io
scheme_count: 2
schemes:
- authorization: the k9 endpoint handlers will authorize the caller's actions. They do that by verifying the API caller ARN is in the set of approved principals for the k9 customer account.
  description: Authenticate requests to the k9 Security API by signing your API request using the AWS SigV4 signing process. k9's API is serviced by an AWS API Gateway with IAM authentication enabled.
  examples:
  - Python (aws-requests-auth BotoAWSRequestsAuth)
  - Go (aws-sdk-go-v2 v4.SignHTTP
  - from k9-cli)
  name: aws-sigv4
  scheme: AWS4-HMAC-SHA256
  signing_region_example: us-east-1
  signing_service: execute-api
  surface: REST API (https://api.k9security.io)
  type: http
- description: 'Authentication: OAuth (browser sign-in on first connect; no API key)'
  docs: https://docs.k9security.io/MCP/
  name: mcp-oauth
  note: The docs publish no scope list. The authorization server is recorded elsewhere in this repo from the server's protected-resource metadata, not from this page.
  surface: MCP server (https://mcp.k9security.io/mcp)
  type: oauth2
slug: k9security-io-authentication
source_filename: k9security-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.k9security.io/API/authentication-and-authorization/\ndocs: https://docs.k9security.io/API/authentication-and-authorization/\nschemes:\n- name: aws-sigv4\n  type: http\n  scheme: AWS4-HMAC-SHA256\n  surface: REST API (https://api.k9security.io)\n  description: \"Authenticate requests to the k9 Security API by signing your API request using the AWS SigV4 signing process. k9's API is serviced by an AWS API Gateway with IAM authentication enabled.\"\n  signing_service: execute-api\n  signing_region_example: us-east-1\n  authorization: \"the k9 endpoint handlers will authorize the caller's actions. They do that by verifying the API caller ARN is in the set of approved principals for the k9 customer account.\"\n  examples: [Python (aws-requests-auth BotoAWSRequestsAuth), Go (aws-sdk-go-v2 v4.SignHTTP, from k9-cli)]\n- name: mcp-oauth\n  type: oauth2\n  surface: MCP server (https://mcp.k9security.io/mcp)\n  description:\
  \ \"Authentication: OAuth (browser sign-in on first connect; no API key)\"\n  docs: https://docs.k9security.io/MCP/\n  note: The docs publish no scope list. The authorization server is recorded elsewhere in this repo from the server's protected-resource metadata, not from this page.\n"
source_yaml_url: https://artifacts.apis.io/k9security-io/authentication/k9security-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Security
- Cloud Security
- Amazon Web Services
- Identity and Access Management
- Vulnerability Management
- MCP
---
