---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: strac-anonymize-api-openapi.yml
  format: yaml
  label: Strac Anonymize API
  slug: strac-anonymize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-anonymize-api-openapi.yml
- filename: strac-audit-log-api-openapi.yml
  format: yaml
  label: Strac Audit log API
  slug: strac-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-audit-log-api-openapi.yml
- filename: strac-audits-api-openapi.yml
  format: yaml
  label: Strac Audits API
  slug: strac-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-audits-api-openapi.yml
- filename: strac-controls-api-openapi.yml
  format: yaml
  label: Strac Controls API
  slug: strac-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-controls-api-openapi.yml
- filename: strac-data-security-risk-api-openapi.yml
  format: yaml
  label: Strac Data Security Risk API
  slug: strac-data-security-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-data-security-risk-api-openapi.yml
- filename: strac-detect-api-openapi.yml
  format: yaml
  label: Strac Detect API
  slug: strac-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-detect-api-openapi.yml
- filename: strac-document-api-openapi.yml
  format: yaml
  label: Strac Document API
  slug: strac-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-document-api-openapi.yml
- filename: strac-documents-api-openapi.yml
  format: yaml
  label: Strac Documents API
  slug: strac-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-documents-api-openapi.yml
- filename: strac-frameworks-api-openapi.yml
  format: yaml
  label: Strac Frameworks API
  slug: strac-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-frameworks-api-openapi.yml
- filename: strac-personnel-api-openapi.yml
  format: yaml
  label: Strac Personnel API
  slug: strac-personnel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-personnel-api-openapi.yml
- filename: strac-policies-api-openapi.yml
  format: yaml
  label: Strac Policies API
  slug: strac-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-policies-api-openapi.yml
- filename: strac-proxy-api-openapi.yml
  format: yaml
  label: Strac Proxy API
  slug: strac-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-proxy-api-openapi.yml
- filename: strac-redact-api-openapi.yml
  format: yaml
  label: Strac Redact API
  slug: strac-redact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-redact-api-openapi.yml
- filename: strac-sftp-proxy-api-openapi.yml
  format: yaml
  label: Strac SFTP Proxy API
  slug: strac-sftp-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-sftp-proxy-api-openapi.yml
- filename: strac-tests-api-openapi.yml
  format: yaml
  label: Strac Tests API
  slug: strac-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-tests-api-openapi.yml
- filename: strac-token-api-openapi.yml
  format: yaml
  label: Strac Token API
  slug: strac-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-token-api-openapi.yml
- filename: strac-tokens-api-openapi.yml
  format: yaml
  label: Strac Tokens API
  slug: strac-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-tokens-api-openapi.yml
- filename: strac-trust-portal-api-openapi.yml
  format: yaml
  label: Strac Trust portal API
  slug: strac-trust-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-trust-portal-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Strac Authentication
name_suffix: Authentication
oauth_flows: []
overview: Strac secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Strac
provider_slug: strac
scheme_count: 2
schemes:
- description: Personal Access Token (`strac_pat_*`). Mint via POST /api/companies/{companyId}/pats. The token is scoped; each operation lists its required scope.
  name: patBearer
  scheme: bearer
  sources:
  - openapi/strac-comply-openapi.yml
  type: http
- description: To obtain API keys, please reach out to `hello@strac.io`.
  in: header
  name: API_Key
  parameter: X-Api-Key
  sources:
  - openapi/strac-dlp-openapi.yml
  type: apiKey
slug: strac-authentication
source_filename: strac-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/strac-comply-openapi.yml, openapi/strac-dlp-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: patBearer\n  type: http\n  scheme: bearer\n  description: Personal Access Token (`strac_pat_*`). Mint via POST /api/companies/{companyId}/pats.\n    The token is scoped; each operation lists its required scope.\n  sources:\n  - openapi/strac-comply-openapi.yml\n- name: API_Key\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: To obtain API keys, please reach out to `hello@strac.io`.\n  sources:\n  - openapi/strac-dlp-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/strac/authentication/strac-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Data Loss Prevention
- Data Security
- Tokenization
- Redaction
- PII
- Compliance
- SOC 2
- AI Security
- MCP
---
