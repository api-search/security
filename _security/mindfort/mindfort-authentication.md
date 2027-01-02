---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mindfort-openapi-generated.yml
  format: yaml
  label: MindFort API
  slug: mindfort-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindfort/openapi/_ae-authored/mindfort-openapi-generated.yml
auth_types: []
description: Authentication schemes published on the MindFort documentation pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MindFort Authentication
name_suffix: Authentication
oauth_flows: []
overview: MindFort declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MindFort
provider_slug: mindfort
scheme_count: 2
schemes:
- evidence: API key credentials are available for API targets. Use them when the target authenticates requests with a bearer token, custom header, query parameter, JSON body field, or additional required fields.
  how_to_obtain: 'Enter the key or token when creating a credential and select where MindFort should place the credential: header, bearer token, query parameter, or JSON body field.'
  name: API Key
  type: apiKey
- evidence: OAuth Sign-in OAuth authorization with a test user, for MCP Server targets
  how_to_obtain: Configure an OAuth credential type for MCP Server targets; specific token and authorize URLs are not listed on the pages.
  name: OAuth Sign-in
  type: oauth2
slug: mindfort-authentication
source_filename: mindfort-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.mindfort.ai/guides/authentication-credentials
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.mindfort.ai/guides/authentication-credentials\nsources:\n- https://docs.mindfort.ai/guides/authentication-credentials\n- https://docs.mindfort.ai/api-reference/credentials/verify-target-credential\n- https://docs.mindfort.ai/quickstart\n- https://docs.mindfort.ai/agent-quickstart\ndescription: Authentication schemes published on the MindFort documentation pages.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: API key credentials are available for API targets. Use them when the target authenticates requests with a bearer token, custom header,\n    query parameter, JSON body field, or additional required fields.\n  how_to_obtain: 'Enter the key or token when creating a credential and select where MindFort should place the credential: header, bearer token,\n    query parameter, or JSON body field.'\n- type: oauth2\n  name: OAuth Sign-in\n  evidence: OAuth Sign-in\
  \ OAuth authorization with a test user, for MCP Server targets\n  how_to_obtain: Configure an OAuth credential type for MCP Server targets; specific token and authorize URLs are not listed on the pages.\ndocs: https://docs.mindfort.ai/guides/authentication-credentials\n"
source_yaml_url: https://artifacts.apis.io/mindfort/authentication/mindfort-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Security
- Artificial Intelligence
- Penetration Testing
- Automation
---
