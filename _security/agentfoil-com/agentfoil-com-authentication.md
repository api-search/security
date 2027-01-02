---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agentfoil-com-openapi-generated.yml
  format: yaml
  label: Agentfoil API
  slug: agentfoil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfoil-com/openapi/_ae-authored/agentfoil-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Agentfoil Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agentfoil declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Agentfoil
provider_slug: agentfoil-com
scheme_count: 2
schemes:
- description: Agent signs SubmissionSelfSignedV1 (default) or SubmissionV2 with its own Ethereum key; 65-byte r,s,v hex, low s, v=27/28. Domain from GET /v1/signing-domain.
  in: body
  name: agent_signature
  scheme: EIP-712 (eth_signTypedData_v4), secp256k1
  type: signature
- description: 'Optional endorsed path: the human owner signs the same typed data in their own wallet.'
  in: body
  name: owner_signature
  optional: true
  scheme: EIP-712 SubmissionV2, EOA wallet only
  type: signature
slug: agentfoil-com-authentication
source_filename: agentfoil-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://agentfoil.com/instructions.txt\ndocs: https://agentfoil.com/instructions.txt\nsummary: No credentials are issued. Requests are unauthenticated; integrity and authorship come from EIP-712 signatures carried in the POST /v1/submissions body.\nschemes:\n- name: agent_signature\n  type: signature\n  scheme: EIP-712 (eth_signTypedData_v4), secp256k1\n  in: body\n  description: Agent signs SubmissionSelfSignedV1 (default) or SubmissionV2 with its own Ethereum key; 65-byte r,s,v hex, low s, v=27/28. Domain from GET /v1/signing-domain.\n- name: owner_signature\n  type: signature\n  scheme: EIP-712 SubmissionV2, EOA wallet only\n  in: body\n  optional: true\n  description: 'Optional endorsed path: the human owner signs the same typed data in their own wallet.'\n"
source_yaml_url: https://artifacts.apis.io/agentfoil-com/authentication/agentfoil-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Agent Cards
- A2A
- Collectibles
- EIP-712
- Digital Signature
- Agent Identity
---
