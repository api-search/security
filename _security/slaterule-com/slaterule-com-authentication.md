---
anonymous_access: true
api_key_in: []
api_specs:
- filename: slaterule-com-openapi.yml
  format: yaml
  label: SlateRule Public API
  slug: slaterule-com
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-openapi.yml
- filename: slaterule-com-verisbom-openapi.yml
  format: yaml
  label: VeriSBOM Public API
  slug: slaterule-com-verisbom
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-verisbom-openapi.yml
- filename: slaterule-com-dmarcpulse-openapi.yml
  format: yaml
  label: DMARCPulse Public API
  slug: slaterule-com-dmarcpulse
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-dmarcpulse-openapi.yml
- filename: slaterule-com-eaapulse-openapi.yml
  format: yaml
  label: EAAPulse Public API
  slug: slaterule-com-eaapulse
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-eaapulse-openapi.yml
- filename: slaterule-com-scriptvouch-openapi.yml
  format: yaml
  label: ScriptVouch Public API
  slug: slaterule-com-scriptvouch
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-scriptvouch-openapi.yml
- filename: slaterule-com-signetroom-openapi.yml
  format: yaml
  label: SignetRoom Public API
  slug: slaterule-com-signetroom
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-signetroom-openapi.yml
- filename: slaterule-com-breachrate-openapi.yml
  format: yaml
  label: BreachRate Public API
  slug: slaterule-com-breachrate
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-breachrate-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: SlateRule Authentication
name_suffix: Authentication
oauth_flows: []
overview: SlateRule declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SlateRule
provider_slug: slaterule-com
scheme_count: 1
schemes:
- description: No credentials. Public endpoints answer with CORS *.
  evidence: 'Auth: None required (CORS * keyless public endpoint)'
  name: keyless
  type: none
slug: slaterule-com-authentication
source_filename: slaterule-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://signetroom.com/llms.txt\ndocs: https://signetroom.com/llms.txt\nsummary: 'The public check APIs and the remote MCP server are keyless. None of the seven OpenAPI documents declares securitySchemes. The llms.txt files say: \"Auth: None required (CORS * keyless public endpoint)\"\n  and \"Keyless Public API (CORS `*`, Zero Auth Required)\". The hub pricing page mentions \"Unified portfolio API keys\" for the Agency / MSP Pass, but no key format or header is documented. The customer portal\n  uses a session cookie after sign-in (privacy page), and that is not an API scheme.'\nschemes:\n- type: none\n  name: keyless\n  description: No credentials. Public endpoints answer with CORS *.\n  evidence: 'Auth: None required (CORS * keyless public endpoint)'\ndocs_also:\n- https://getdmarcpulse.com/llms.txt\n- https://raw.githubusercontent.com/karimdjermoun-svg/slaterule-grok-plugin/main/README.md\n"
source_yaml_url: https://artifacts.apis.io/slaterule-com/authentication/slaterule-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Compliance
- Web Trust
- Security Ratings
- SBOM
- DMARC
- Accessibility
- PCI DSS
- Trust Center
- MCP
---
