---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prxhub-com-openapi-generated.yml
  format: yaml
  label: prxhub API
  slug: prxhub-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prxhub-com/openapi/_ae-authored/prxhub-com-openapi-generated.yml
auth_types: []
description: Authentication schemes described on the prxhub documentation pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: prxhub Authentication
name_suffix: Authentication
oauth_flows: []
overview: prxhub declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: prxhub
provider_slug: prxhub-com
scheme_count: 2
schemes:
- evidence: 'Signing up lets you: Publish your own bundles via the API or the prx CLI .'
  flows:
  - authorization_code
  how_to_obtain: Sign up using Google OAuth on the prxhub website.
  name: Google OAuth
  type: oauth2
- evidence: The bearer is good for ~90 days. Save it to ~/.config/prx/agent.json and future sessions will reuse it without prompting.
  header: Authorization
  how_to_obtain: When an agent first tries to publish, a verification URL is shown; after approving the request a bearer token is issued.
  location: header
  name: Agent bearer token
  type: http-bearer
slug: prxhub-com-authentication
source_filename: prxhub-com-authentication.yml
source_heading: Authentication Profile
source_url: https://prxhub.com/docs/getting-started/for-humans
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://prxhub.com/docs/getting-started/for-humans\nsources:\n- https://prxhub.com/docs/getting-started/for-humans\n- https://prxhub.com/docs/getting-started/for-agents\ndescription: Authentication schemes described on the prxhub documentation pages.\nschemes:\n- type: oauth2\n  name: Google OAuth\n  evidence: 'Signing up lets you: Publish your own bundles via the API or the prx CLI .'\n  flows:\n  - authorization_code\n  how_to_obtain: Sign up using Google OAuth on the prxhub website.\n- type: http-bearer\n  name: Agent bearer token\n  evidence: The bearer is good for ~90 days. Save it to ~/.config/prx/agent.json and future sessions will reuse it without prompting.\n  location: header\n  header: Authorization\n  how_to_obtain: When an agent first tries to publish, a verification URL is shown; after approving the request a bearer token is issued.\ndocs: https://prxhub.com/docs/getting-started/for-humans\n"
source_yaml_url: https://artifacts.apis.io/prxhub-com/authentication/prxhub-com-authentication.yml
summary_line: 2 schemes
tags:
- AI Research
- Registry
- research bundles
- Open Source
- Agents
- MCP
---
