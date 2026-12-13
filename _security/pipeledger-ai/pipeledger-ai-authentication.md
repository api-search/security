---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for PipeLedger AI
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PipeLedger AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: PipeLedger AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PipeLedger AI
provider_slug: pipeledger-ai
scheme_count: 1
schemes:
- evidence: PipeLedger uses OAuth 2.1 authorization code flow with PKCE.
  flows:
  - authorization_code
  - client_credentials
  how_to_obtain: Obtain an organization Credential ID and client secret from an Owner or Admin through an approved secret manager.
  name: PipeLedger OAuth
  type: oauth2
slug: pipeledger-ai-authentication
source_filename: pipeledger-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://pipeledger.ai/docs/oauth-mcp-setup
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pipeledger.ai/docs/oauth-mcp-setup\nsources:\n- https://pipeledger.ai/docs/oauth-mcp-setup\n- https://pipeledger.ai/docs/setup\ndescription: Authentication methods for PipeLedger AI\nschemes:\n- type: oauth2\n  name: PipeLedger OAuth\n  evidence: PipeLedger uses OAuth 2.1 authorization code flow with PKCE.\n  flows:\n  - authorization_code\n  - client_credentials\n  how_to_obtain: Obtain an organization Credential ID and client secret from an Owner or Admin through an approved secret manager.\ndocs: https://pipeledger.ai/docs/oauth-mcp-setup\n"
source_yaml_url: https://artifacts.apis.io/pipeledger-ai/authentication/pipeledger-ai-authentication.yml
summary_line: 1 scheme
tags:
- Finance
- Artificial Intelligence
- Data Pipeline
- Security
- Enterprise
---
