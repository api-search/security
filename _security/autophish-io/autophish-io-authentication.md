---
anonymous_access: false
api_key_in: []
api_specs:
- filename: autophish-io-autopilot-api-openapi.yml
  format: yaml
  label: AutoPhish Autopilot API
  slug: autophish-io-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-autopilot-api-openapi.yml
- filename: autophish-io-campaigns-api-openapi.yml
  format: yaml
  label: AutoPhish Campaigns API
  slug: autophish-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-campaigns-api-openapi.yml
- filename: autophish-io-companies-api-openapi.yml
  format: yaml
  label: AutoPhish Companies API
  slug: autophish-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-companies-api-openapi.yml
- filename: autophish-io-company-api-openapi.yml
  format: yaml
  label: AutoPhish Company API
  slug: autophish-io-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-company-api-openapi.yml
- filename: autophish-io-directorysync-api-openapi.yml
  format: yaml
  label: AutoPhish Directory Sync API
  slug: autophish-io-directorysync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-directorysync-api-openapi.yml
- filename: autophish-io-domains-api-openapi.yml
  format: yaml
  label: AutoPhish Domains API
  slug: autophish-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-domains-api-openapi.yml
- filename: autophish-io-editor-api-openapi.yml
  format: yaml
  label: AutoPhish Editor API
  slug: autophish-io-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-editor-api-openapi.yml
- filename: autophish-io-executions-api-openapi.yml
  format: yaml
  label: AutoPhish Executions API
  slug: autophish-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-executions-api-openapi.yml
- filename: autophish-io-meta-api-openapi.yml
  format: yaml
  label: AutoPhish Meta API
  slug: autophish-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-meta-api-openapi.yml
- filename: autophish-io-phishing-api-openapi.yml
  format: yaml
  label: AutoPhish Phishing API
  slug: autophish-io-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-phishing-api-openapi.yml
- filename: autophish-io-reports-api-openapi.yml
  format: yaml
  label: AutoPhish Reports API
  slug: autophish-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-reports-api-openapi.yml
- filename: autophish-io-securityscans-api-openapi.yml
  format: yaml
  label: AutoPhish Security Scans API
  slug: autophish-io-securityscans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-securityscans-api-openapi.yml
- filename: autophish-io-targetlists-api-openapi.yml
  format: yaml
  label: AutoPhish Target Lists API
  slug: autophish-io-targetlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-targetlists-api-openapi.yml
- filename: autophish-io-team-api-openapi.yml
  format: yaml
  label: AutoPhish Team API
  slug: autophish-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-team-api-openapi.yml
- filename: autophish-io-audit-log-api-openapi.yml
  format: yaml
  label: AutoPhish Audit Log API
  slug: autophish-io-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-audit-log-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AutoPhish Authentication
name_suffix: Authentication
oauth_flows: []
overview: AutoPhish secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AutoPhish
provider_slug: autophish-io
scheme_count: 1
schemes:
- bearerFormat: APIKey
  description: 'Use `Authorization: Bearer <api_key>`.


    New API keys must also send `X-Company-Id` on every tenant-scoped endpoint. Keys migrated

    from the legacy single-company model may omit it to use their immutable compatibility

    default. Assignment count is never used to infer a company.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/autophish-io-openapi.yml
  type: http
slug: autophish-io-authentication
source_filename: autophish-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://autophish.io/api/v1/openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: APIKey\n  description: 'Use `Authorization: Bearer <api_key>`.\n\n\n    New API keys must also send `X-Company-Id` on every tenant-scoped endpoint. Keys migrated\n\n    from the legacy single-company model may omit it to use their immutable compatibility\n\n    default. Assignment count is never used to infer a company.'\n  sources:\n  - openapi/autophish-io-openapi.yml\ndocs: https://autophish.io/docs/api\nkey_format: apk_<prefix>_<secret> (from the MCP server API-key configuration example)\nkey_management: Create the key under Settings → API Keys (per https://autophish.io/mcp-server).\ntenant_header:\n  name: X-Company-Id\n  note: Required on every tenant-scoped endpoint for new API keys; selects the assigned company.\noauth:\n  applies_to: remote MCP server https://autophish.io/api/mcp\n\
  \  protected_resource_metadata: https://autophish.io/.well-known/oauth-protected-resource\n  authorization_servers:\n  - https://autophish.io/api/auth\n  note: MCP clients that support OAuth open an AutoPhish sign-in and consent screen to pick companies and permissions; the REST API spec declares only bearer API keys.\nmcp_docs: https://autophish.io/mcp-server\n"
source_yaml_url: https://artifacts.apis.io/autophish-io/authentication/autophish-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Security Awareness
- Phishing Simulation
- Cybersecurity
- Training
- MCP
- Email Security
---
