---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prooftask-com-c-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery C API
  slug: prooftask-com-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-c-api-openapi.yml
- filename: prooftask-com-discover-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery Discover API
  slug: prooftask-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-discover-api-openapi.yml
- filename: prooftask-com-public-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery Public API
  slug: prooftask-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-public-api-openapi.yml
- filename: prooftask-com-well-known-api-openapi.yml
  format: yaml
  label: ProofTask | Client approval and proof of delivery .well Known API
  slug: prooftask-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prooftask-com/openapi/prooftask-com-well-known-api-openapi.yml
auth_types:
- http-bearer
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ProofTask | Client approval and proof of delivery Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProofTask | Client approval and proof of delivery secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ProofTask | Client approval and proof of delivery
provider_slug: prooftask-com
scheme_count: 1
schemes:
- evidence: 'authorization: ''Bearer '' + token'
  header: Authorization
  how_to_obtain: Set PROOFTASK_AGENT_TOKEN_FILE to a JSON file containing the token, as shown in the quickstart scripts.
  location: header
  name: Bearer token
  type: http-bearer
slug: prooftask-com-authentication
source_filename: prooftask-com-authentication.yml
source_heading: Authentication Profile
source_url: https://prooftask.com/developers/quickstart-buyer-agent.md
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://prooftask.com/developers/quickstart-buyer-agent.md\nsources:\n- https://prooftask.com/developers/quickstart-buyer-agent.md\n- https://prooftask.com/developers/quickstart-supplier-agent.md\n- https://prooftask.com/developers/quickstart-mcp.md\n- https://prooftask.com/developers/sandbox\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'authorization: ''Bearer '' + token'\n  location: header\n  header: Authorization\n  how_to_obtain: Set PROOFTASK_AGENT_TOKEN_FILE to a JSON file containing the token, as shown in the quickstart scripts.\ndocs: https://prooftask.com/developers/quickstart-buyer-agent.md\n"
source_yaml_url: https://artifacts.apis.io/prooftask-com/authentication/prooftask-com-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- Company
- Approval
- Delivery
- OutcomePricing
- SaaS
---
