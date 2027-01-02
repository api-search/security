---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cloudcostwise-io-openapi-generated.yml
  format: yaml
  label: CloudWise Application API
  slug: cloudcostwise-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudcostwise-io/openapi/_ae-authored/cloudcostwise-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CloudWise Authentication
name_suffix: Authentication
oauth_flows: []
overview: CloudWise declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CloudWise
provider_slug: cloudcostwise-io
scheme_count: 2
schemes:
- applies_to:
  - /api/v1/metrics
  header: Authorization
  in: header
  key_prefix: cw_
  lifecycle:
    expiry: no expiry by default; 30 days, 90 days or 1 year selectable
    max_active_per_user: 5
    rotation: Rotate issues a new key with the same name; the old key keeps working for 24 hours
    storage: SHA-256 hashed at rest; shown only once
  name: cloudwiseApiKey
  plan: Shield or above (403 when the plan drops below Shield)
  scheme: bearer
  type: http
- description: The cloudcostwise CLI and MCP server sign AWS API calls with the user's own read-only AWS credentials (standard credential chain or --profile); the hosted product uses an assumed read-only IAM role created by a CloudFormation stack.
  docs: https://cloudcostwise.io/cli
  name: awsCredentials
  type: external
slug: cloudcostwise-io-authentication
source_filename: cloudcostwise-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.cloudcostwise.io/guide/prometheus-integration\n- https://docs.cloudcostwise.io/guide/troubleshooting\ndocs: https://docs.cloudcostwise.io/guide/prometheus-integration\nsummary: There is no general public API. Shield and above create cw_ API keys in Settings, API Keys; a key works only on /api/v1/metrics and only as an Authorization Bearer header (a key in the URL is refused with 401). The local CLI/MCP server uses the user's own AWS credentials and no CloudWise credential.\nschemes:\n- name: cloudwiseApiKey\n  type: http\n  scheme: bearer\n  key_prefix: cw_\n  in: header\n  header: Authorization\n  applies_to:\n  - /api/v1/metrics\n  lifecycle:\n    max_active_per_user: 5\n    expiry: no expiry by default; 30 days, 90 days or 1 year selectable\n    rotation: Rotate issues a new key with the same name; the old key keeps working for 24 hours\n    storage: SHA-256 hashed at rest; shown only once\n  plan: Shield\
  \ or above (403 when the plan drops below Shield)\n- name: awsCredentials\n  type: external\n  description: The cloudcostwise CLI and MCP server sign AWS API calls with the user's own read-only AWS credentials (standard credential chain or --profile); the hosted product uses an assumed read-only IAM role created by a CloudFormation stack.\n  docs: https://cloudcostwise.io/cli\n"
source_yaml_url: https://artifacts.apis.io/cloudcostwise-io/authentication/cloudcostwise-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Amazon Web Services
- Cloud Cost Optimization
- FinOps
- MCP
- CLI
- Prometheus
- Open Source
---
