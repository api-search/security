---
anonymous_access: false
api_key_in: []
api_specs:
- filename: actualplatform-com-api-scan-api-openapi.yml
  format: yaml
  label: Actual Api Scan API
  slug: actualplatform-com-api-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-api-scan-api-openapi.yml
- filename: actualplatform-com-ereceipts-api-openapi.yml
  format: yaml
  label: Actual Ereceipts API
  slug: actualplatform-com-ereceipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-ereceipts-api-openapi.yml
- filename: actualplatform-com-health-api-openapi.yml
  format: yaml
  label: Actual Health API
  slug: actualplatform-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-health-api-openapi.yml
- filename: actualplatform-com-monetization-api-openapi.yml
  format: yaml
  label: Actual Monetization API
  slug: actualplatform-com-monetization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-monetization-api-openapi.yml
- filename: actualplatform-com-process-api-openapi.yml
  format: yaml
  label: Actual Process API
  slug: actualplatform-com-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-process-api-openapi.yml
- filename: actualplatform-com-product-lookup-api-openapi.yml
  format: yaml
  label: Actual Product Lookup API
  slug: actualplatform-com-product-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-product-lookup-api-openapi.yml
- filename: actualplatform-com-purchase-validation-api-openapi.yml
  format: yaml
  label: Actual Purchase Validation API
  slug: actualplatform-com-purchase-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-purchase-validation-api-openapi.yml
auth_types:
- apiKey
- http-basic
description: Authentication methods documented for Actual platform APIs
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Actual Authentication
name_suffix: Authentication
oauth_flows: []
overview: Actual secures its APIs with apiKey and http-basic across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Actual
provider_slug: actualplatform-com
scheme_count: 5
schemes:
- evidence: 'curl -X POST https://api.blinkreceipt.com/ereceipts/config \ -H "api-key: YOUR_API_KEY" \ -H "Content-Type: application/json" \ -d ''{ "results_endpoint": "https://your-server.com/webhooks/ereceipts", "day_cutoff": 14 }'''
  header: api-key
  how_to_obtain: Obtain an active BlinkReceipt API key as described in the prerequisites.
  location: header
  name: api-key
  type: apiKey
- evidence: Add the license_key as part of the request body in every API call.
  how_to_obtain: Contact your BlinkReceipt account manager or request a trial key via the Actual Developer Hub.
  location: body
  name: license_key
  type: apiKey
- evidence: Username/password credentials for retailers that support direct credential authentication.
  how_to_obtain: Provide the account username (or email) and password directly to the SDK.
  location: unspecified
  name: username/password
  note: Retailer account credentials passed to the Digital Receipt SDK for account linking, not an API authentication scheme.
  type: http-basic
- api: Product Intelligence API
  docs: https://docs.actualplatform.com/docs/other-apis/product-intelligence/making-requests
  evidence: Pass your API key with every request in the X-API-Key header field
  header: X-API-Key
  how_to_obtain: provided by your account rep
  location: header
  name: X-API-Key
  type: apiKey
- api: Email Forwarding API
  docs: https://docs.actualplatform.com/docs/other-apis/email-forwarding/overview
  evidence: All requests require a web_api_key query parameter provided by your BlinkReceipt account team.
  location: query
  name: web_api_key
  type: apiKey
slug: actualplatform-com-authentication
source_filename: actualplatform-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.actualplatform.com:443/docs/digitalreceipt/Android/sdk-full-reference/credentials/
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.actualplatform.com:443/docs/digitalreceipt/Android/sdk-full-reference/credentials/\nsources:\n- https://docs.actualplatform.com:443/docs/digitalreceipt/Android/sdk-full-reference/credentials/\n- https://docs.actualplatform.com:443/docs/digitalreceipt/E-Receipt%20API/getting-started/\n- https://docs.actualplatform.com:443/docs/paperreceipt/Scan%20API/getting-started/\n- https://docs.actualplatform.com/docs/other-apis/product-intelligence/making-requests\n- https://docs.actualplatform.com/docs/other-apis/email-forwarding/overview\ndescription: Authentication methods documented for Actual platform APIs\nschemes:\n- type: apiKey\n  name: api-key\n  evidence: 'curl -X POST https://api.blinkreceipt.com/ereceipts/config \\ -H \"api-key: YOUR_API_KEY\" \\ -H \"Content-Type: application/json\" \\ -d ''{ \"results_endpoint\": \"https://your-server.com/webhooks/ereceipts\",\n\
  \    \"day_cutoff\": 14 }'''\n  location: header\n  header: api-key\n  how_to_obtain: Obtain an active BlinkReceipt API key as described in the prerequisites.\n- type: apiKey\n  name: license_key\n  evidence: Add the license_key as part of the request body in every API call.\n  location: body\n  how_to_obtain: Contact your BlinkReceipt account manager or request a trial key via the Actual Developer Hub.\n- type: http-basic\n  name: username/password\n  evidence: Username/password credentials for retailers that support direct credential authentication.\n  location: unspecified\n  how_to_obtain: Provide the account username (or email) and password directly to the SDK.\n  note: Retailer account credentials passed to the Digital Receipt SDK for account linking, not an API authentication scheme.\n- type: apiKey\n  name: X-API-Key\n  location: header\n  header: X-API-Key\n  api: Product Intelligence API\n  evidence: Pass your API key with every request in the X-API-Key header field\n  how_to_obtain:\
  \ provided by your account rep\n  docs: https://docs.actualplatform.com/docs/other-apis/product-intelligence/making-requests\n- type: apiKey\n  name: web_api_key\n  location: query\n  api: Email Forwarding API\n  evidence: All requests require a web_api_key query parameter provided by your BlinkReceipt account team.\n  docs: https://docs.actualplatform.com/docs/other-apis/email-forwarding/overview\ndocs: https://docs.actualplatform.com:443/docs/digitalreceipt/Android/sdk-full-reference/credentials/\n"
source_yaml_url: https://artifacts.apis.io/actualplatform-com/authentication/actualplatform-com-authentication.yml
summary_line: apiKey/http-basic · 5 schemes
tags:
- Company
- Receipts
- Receipt Scanning
- OCR
- Purchase Data
- Product Intelligence
- Promotions
- Loyalty
- E-Receipts
- Consumer Data
---
