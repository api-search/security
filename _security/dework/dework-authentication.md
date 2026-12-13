---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dework-openapi-generated.yml
  format: yaml
  label: Dework API
  slug: dework-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dework/openapi/_ae-authored/dework-openapi-generated.yml
auth_types: []
description: Authentication for Paragraph APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dework Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dework declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dework
provider_slug: dework
scheme_count: 1
schemes:
- evidence: 'Auth: Authorization: Bearer <key> , with the key read from PARAGRAPH_API_KEY'
  header: Authorization
  how_to_obtain: Create a key in the Paragraph app under Settings → API keys and set the PARAGRAPH_API_KEY environment variable.
  location: header
  name: Paragraph API Key
  type: http-bearer
slug: dework-authentication
source_filename: dework-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.paragraph.com/developers/agent-setup
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.paragraph.com/developers/agent-setup\nsources:\n- https://docs.paragraph.com/developers/agent-setup\n- https://docs.paragraph.com/getting-started/import-your-publication\n- https://docs.paragraph.com/getting-started/quickstart\n- https://docs.paragraph.com/getting-started/workspace-tour\ndescription: Authentication for Paragraph APIs\nschemes:\n- type: http-bearer\n  name: Paragraph API Key\n  evidence: 'Auth: Authorization: Bearer <key> , with the key read from PARAGRAPH_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the Paragraph app under Settings → API keys and set the PARAGRAPH_API_KEY environment variable.\nnote: No OAuth2, apiKey, http-basic, jwt, hmac, mtls, or other schemes are documented on the provided pages.\ndocs: https://docs.paragraph.com/developers/agent-setup\n"
source_yaml_url: https://artifacts.apis.io/dework/authentication/dework-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Crypto Tools
- Web3
- DAO
- Task Management
- Bounties
- Project Management
- Decentralized Work
---
