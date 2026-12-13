---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dynamicdocumentapi-com-account-api-openapi.yml
  format: yaml
  label: Dynamic Document API Account API
  slug: dynamicdocumentapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-account-api-openapi.yml
- filename: dynamicdocumentapi-com-batches-api-openapi.yml
  format: yaml
  label: Dynamic Document API Batches API
  slug: dynamicdocumentapi-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-batches-api-openapi.yml
- filename: dynamicdocumentapi-com-e-invoices-api-openapi.yml
  format: yaml
  label: Dynamic Document API E Invoices API
  slug: dynamicdocumentapi-com-e-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-e-invoices-api-openapi.yml
- filename: dynamicdocumentapi-com-email-api-openapi.yml
  format: yaml
  label: Dynamic Document API Email API
  slug: dynamicdocumentapi-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-email-api-openapi.yml
- filename: dynamicdocumentapi-com-pdf-tools-api-openapi.yml
  format: yaml
  label: Dynamic Document API PDF tools API
  slug: dynamicdocumentapi-com-pdf-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-pdf-tools-api-openapi.yml
- filename: dynamicdocumentapi-com-renders-api-openapi.yml
  format: yaml
  label: Dynamic Document API Renders API
  slug: dynamicdocumentapi-com-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-renders-api-openapi.yml
- filename: dynamicdocumentapi-com-signed-links-api-openapi.yml
  format: yaml
  label: Dynamic Document API Signed links API
  slug: dynamicdocumentapi-com-signed-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-signed-links-api-openapi.yml
- filename: dynamicdocumentapi-com-storage-api-openapi.yml
  format: yaml
  label: Dynamic Document API Storage API
  slug: dynamicdocumentapi-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-storage-api-openapi.yml
- filename: dynamicdocumentapi-com-templates-api-openapi.yml
  format: yaml
  label: Dynamic Document API Templates API
  slug: dynamicdocumentapi-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-templates-api-openapi.yml
- filename: dynamicdocumentapi-com-uploads-api-openapi.yml
  format: yaml
  label: Dynamic Document API Uploads API
  slug: dynamicdocumentapi-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-uploads-api-openapi.yml
- filename: dynamicdocumentapi-com-webhooks-api-openapi.yml
  format: yaml
  label: Dynamic Document API Webhooks API
  slug: dynamicdocumentapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for Dynamic Document API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dynamic Document API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dynamic Document API declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dynamic Document API
provider_slug: dynamicdocumentapi-com
scheme_count: 2
schemes:
- evidence: 'Pass the key as a bearer token in the `Authorization` header:'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'Tools that can only set a custom header can send the key in `X-API-Key` instead:'
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
slug: dynamicdocumentapi-com-authentication
source_filename: dynamicdocumentapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://dynamicdocumentapi.com/docs/authentication/index.md
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dynamicdocumentapi.com/docs/authentication/index.md\nsources:\n- https://dynamicdocumentapi.com/docs/authentication/index.md\n- https://dynamicdocumentapi.com/docs/authentication\n- https://dynamicdocumentapi.com/docs/quickstart\n- https://dynamicdocumentapi.com/docs/quickstart/index.md\ndescription: Authentication schemes for Dynamic Document API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Pass the key as a bearer token in the `Authorization` header:'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Tools that can only set a custom header can send the key in `X-API-Key` instead:'\n  location: header\n  header: X-API-Key\nnote: OAuth flows are mentioned only in passing (Zapier, Make, MCP server use OAuth access tokens) but no token or authorize URLs, scopes, or\n  flow details are provided on the pages.\ndocs:\
  \ https://dynamicdocumentapi.com/docs/authentication/index.md\n"
source_yaml_url: https://artifacts.apis.io/dynamicdocumentapi-com/authentication/dynamicdocumentapi-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- PDF
- Document Rendering
- Factur-X
- ZUGFeRD
- XRechnung
- E-Invoicing
- REST API
---
