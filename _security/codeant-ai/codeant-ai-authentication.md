---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods published for CodeAnt AI
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CodeAnt AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: CodeAnt AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CodeAnt AI
provider_slug: codeant-ai
scheme_count: 1
schemes:
- evidence: 'Send the token as a bearer token in the `Authorization` header:'
  header: Authorization
  how_to_obtain: Create a token in CodeAnt AI Settings → API Tokens. The token starts with the prefix `cdt_`.
  location: header
  name: CodeAnt API token
  type: http-bearer
slug: codeant-ai-authentication
source_filename: codeant-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.codeant.ai/application_rules/a07-auth-failures.md
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.codeant.ai/application_rules/a07-auth-failures.md\nsources:\n- https://docs.codeant.ai/application_rules/a07-auth-failures.md\n- https://docs.codeant.ai/setup/gitlab/access-token.md\n- https://docs.codeant.ai/settings/api-tokens.md\n- https://docs.codeant.ai/setup/github.md\ndescription: Authentication methods published for CodeAnt AI\nschemes:\n- type: http-bearer\n  name: CodeAnt API token\n  evidence: 'Send the token as a bearer token in the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token in CodeAnt AI Settings → API Tokens. The token starts with the prefix `cdt_`.\ndocs: https://docs.codeant.ai/application_rules/a07-auth-failures.md\n"
source_yaml_url: https://artifacts.apis.io/codeant-ai/authentication/codeant-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Artificial Intelligence
- DevOps
- Continuous Integration
---
