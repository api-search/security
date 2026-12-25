---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: spiff-com-authentication-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Authentication API
  slug: spiff-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-authentication-api-openapi.yml
- filename: spiff-com-connector-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Connector API
  slug: spiff-com-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-connector-api-openapi.yml
- filename: spiff-com-exports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Exports API
  slug: spiff-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-exports-api-openapi.yml
- filename: spiff-com-imports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Imports API
  slug: spiff-com-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-imports-api-openapi.yml
- filename: spiff-com-mapping-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Mapping API
  slug: spiff-com-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-mapping-api-openapi.yml
- filename: spiff-com-objects-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Objects API
  slug: spiff-com-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-objects-api-openapi.yml
- filename: spiff-com-reports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Reports API
  slug: spiff-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-reports-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Salesforce Spiff Authentication
name_suffix: Authentication
oauth_flows: []
overview: Salesforce Spiff secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Salesforce Spiff
provider_slug: spiff-com
scheme_count: 2
schemes:
- description: HMAC-SHA256 cryptographic hash of the current time, the request body, and a secret key for your company. The signature format is `t={timestamp},v1={digest}`, where `{timestamp}` is a UTC epoch timestamp and `{digest}` is a string representation of the HMAC-SHA256 digest. See [Get Started with Salesforce Spiff Import API and Object API](/docs/sales/spiff/guide/import-object-api-get-started.html).
  docs:
  - https://developer.salesforce.com/docs/sales/spiff/guide/import-object-api-get-started.html
  - https://developer.salesforce.com/docs/sales/spiff/guide/webhook-api-get-started.html
  in: header
  name: signature
  notes:
  - Header value format t={timestamp},v1={digest}; the digest is HMAC-SHA256 over "{timestamp}.{body}".
  - 'Import API and Object API: the company secret key is obtained by contacting Salesforce Customer Support.'
  - 'Webhook API: the webhook secret is generated when the webhook is created in Spiff and cannot be recovered afterwards; new tokens can be generated.'
  - testImport and testWebhook verify the signature without changing data.
  parameter: signature
  sources:
  - openapi/spiff-com-import-openapi.yml
  - openapi/spiff-com-object-openapi.yml
  - openapi/spiff-com-webhook-openapi.yml
  type: apiKey
- bearerFormat: JWT
  description: A bearer token that you obtain from [getAccessToken](/docs/sales/spiff/references/spiff-reporting-api-reference?meta=getAccessToken) with `client_id`, `client_secret`, `audience`, and `grant_type=client_credentials` values specified. This token requires the `reportingApi.CustomReportExport` scope.
  docs:
  - https://developer.salesforce.com/docs/sales/spiff/guide/reporting-api-get-started.html
  - https://developer.salesforce.com/docs/sales/spiff/guide/system-activity-log-export-api-get-started.html
  name: bearerAuth
  notes:
  - A Spiff admin creates a Client ID and Client Secret under Admin > Settings > API Access Management, selecting an application scope (Custom Reports Export or System Activity Log Export).
  - The Client Secret cannot be viewed again or recovered; new values can be generated.
  - The spec declares this as http bearer rather than an oauth2 securityScheme; the client-credentials flow is documented in the guides.
  oauth2_flow:
    audience: https://{subdomain}.spiff.com/api/v1
    grant_type: client_credentials
    scopes:
    - reportingApi.CustomReportExport
    - salApi.SystemActivityLogExport
    token_operation: getAccessToken
    token_url: https://{subdomain}.spiff.com/api/v1/oauth2/token
  scheme: bearer
  sources:
  - openapi/spiff-com-reporting-openapi.yml
  - openapi/spiff-com-system-activity-log-export-openapi.yml
  type: http
slug: spiff-com-authentication
source_filename: spiff-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://developer.salesforce.com/docs/sales/spiff/guide/import-object-api-get-started.html\n- https://developer.salesforce.com/docs/sales/spiff/guide/webhook-api-get-started.html\n- https://developer.salesforce.com/docs/sales/spiff/guide/reporting-api-get-started.html\n- https://developer.salesforce.com/docs/sales/spiff/guide/system-activity-log-export-api-get-started.html\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: signature\n  type: apiKey\n  in: header\n  parameter: signature\n  description: HMAC-SHA256 cryptographic hash of the current time, the request body, and a secret key for your company. The\n    signature format is `t={timestamp},v1={digest}`, where `{timestamp}` is a UTC epoch timestamp and `{digest}` is a string\n    representation of the HMAC-SHA256 digest. See [Get Started with Salesforce Spiff Import API and Object API](/docs/sales/spiff/guide/import-object-api-get-started.html).\n\
  \  sources:\n  - openapi/spiff-com-import-openapi.yml\n  - openapi/spiff-com-object-openapi.yml\n  - openapi/spiff-com-webhook-openapi.yml\n  docs:\n  - https://developer.salesforce.com/docs/sales/spiff/guide/import-object-api-get-started.html\n  - https://developer.salesforce.com/docs/sales/spiff/guide/webhook-api-get-started.html\n  notes:\n  - Header value format t={timestamp},v1={digest}; the digest is HMAC-SHA256 over \"{timestamp}.{body}\".\n  - 'Import API and Object API: the company secret key is obtained by contacting Salesforce Customer Support.'\n  - 'Webhook API: the webhook secret is generated when the webhook is created in Spiff and cannot be recovered afterwards;\n    new tokens can be generated.'\n  - testImport and testWebhook verify the signature without changing data.\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: A bearer token that you obtain from [getAccessToken](/docs/sales/spiff/references/spiff-reporting-api-reference?meta=getAccessToken)\n\
  \    with `client_id`, `client_secret`, `audience`, and `grant_type=client_credentials` values specified. This token requires\n    the `reportingApi.CustomReportExport` scope.\n  sources:\n  - openapi/spiff-com-reporting-openapi.yml\n  - openapi/spiff-com-system-activity-log-export-openapi.yml\n  docs:\n  - https://developer.salesforce.com/docs/sales/spiff/guide/reporting-api-get-started.html\n  - https://developer.salesforce.com/docs/sales/spiff/guide/system-activity-log-export-api-get-started.html\n  oauth2_flow:\n    grant_type: client_credentials\n    token_url: https://{subdomain}.spiff.com/api/v1/oauth2/token\n    token_operation: getAccessToken\n    audience: https://{subdomain}.spiff.com/api/v1\n    scopes:\n    - reportingApi.CustomReportExport\n    - salApi.SystemActivityLogExport\n  notes:\n  - A Spiff admin creates a Client ID and Client Secret under Admin > Settings > API Access Management, selecting an application\n    scope (Custom Reports Export or System Activity Log Export).\n\
  \  - The Client Secret cannot be viewed again or recovered; new values can be generated.\n  - The spec declares this as http bearer rather than an oauth2 securityScheme; the client-credentials flow is documented\n    in the guides.\ndocs: https://developer.salesforce.com/docs/sales/spiff/guide/import-object-api-get-started.html\nregions:\n  note: SUBDOMAIN is us1 for the US and eu1 for the EU, per the getting-started guides.\n  source: https://developer.salesforce.com/docs/sales/spiff/guide/import-object-api-get-started.html\ndocs_additional:\n- https://developer.salesforce.com/docs/sales/spiff/guide/webhook-api-get-started.html\n- https://developer.salesforce.com/docs/sales/spiff/guide/reporting-api-get-started.html\n- https://developer.salesforce.com/docs/sales/spiff/guide/system-activity-log-export-api-get-started.html\n"
source_yaml_url: https://artifacts.apis.io/spiff-com/authentication/spiff-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Incentive Compensation Management
- Sales Commissions
- Sales Performance Management
- Revenue Operations
- Salesforce
- Sales Cloud
- Webhooks
---
