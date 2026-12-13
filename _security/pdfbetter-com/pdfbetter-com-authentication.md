---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pdfbetter-com-bulk-fill-api-openapi.yml
  format: yaml
  label: PDFBetter Bulk fill API
  slug: pdfbetter-com-bulk-fill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-bulk-fill-api-openapi.yml
- filename: pdfbetter-com-documents-api-openapi.yml
  format: yaml
  label: PDFBetter Documents API
  slug: pdfbetter-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-documents-api-openapi.yml
- filename: pdfbetter-com-forms-api-openapi.yml
  format: yaml
  label: PDFBetter Forms API
  slug: pdfbetter-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-forms-api-openapi.yml
- filename: pdfbetter-com-signature-requests-api-openapi.yml
  format: yaml
  label: PDFBetter Signature requests API
  slug: pdfbetter-com-signature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-signature-requests-api-openapi.yml
- filename: pdfbetter-com-templates-api-openapi.yml
  format: yaml
  label: PDFBetter Templates API
  slug: pdfbetter-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-templates-api-openapi.yml
- filename: pdfbetter-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: PDFBetter Webhook endpoints API
  slug: pdfbetter-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfbetter-com/openapi/pdfbetter-com-webhook-endpoints-api-openapi.yml
auth_types: []
description: Authentication methods for PDFBetter
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PDFBetter Authentication
name_suffix: Authentication
oauth_flows: []
overview: PDFBetter declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PDFBetter
provider_slug: pdfbetter-com
scheme_count: 1
schemes:
- authorize_url: https://pdfbetter.com/oauth/authorize/
  evidence: Send the person to https://pdfbetter.com/oauth/authorize/ with the authorization-code flow and PKCE (S256).
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Register a client at https://pdfbetter.com/oauth/register/ then have the person authorize via the authorization endpoint and exchange the code at https://pdfbetter.com/oauth/token/.
  location: header
  name: OAuth (assistant platforms)
  scopes:
  - documents:read
  - documents:write
  - forms:read
  - templates:read
  - tools:run
  - ai:use
  - extraction:read
  - extraction:write
  - workflows:read
  - workflows:write
  - workspaces:read
  - workspaces:write
  - analytics:read
  type: oauth2
slug: pdfbetter-com-authentication
source_filename: pdfbetter-com-authentication.yml
source_heading: Authentication Profile
source_url: https://pdfbetter.com/auth.md
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pdfbetter.com/auth.md\nsources:\n- https://pdfbetter.com/auth.md\ndescription: Authentication methods for PDFBetter\nschemes:\n- type: oauth2\n  name: OAuth (assistant platforms)\n  evidence: Send the person to https://pdfbetter.com/oauth/authorize/ with the authorization-code flow and PKCE (S256).\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://pdfbetter.com/oauth/authorize/\n  scopes:\n  - documents:read\n  - documents:write\n  - forms:read\n  - templates:read\n  - tools:run\n  - ai:use\n  - extraction:read\n  - extraction:write\n  - workflows:read\n  - workflows:write\n  - workspaces:read\n  - workspaces:write\n  - analytics:read\n  how_to_obtain: Register a client at https://pdfbetter.com/oauth/register/ then have the person authorize via the authorization endpoint and\n    exchange the code at https://pdfbetter.com/oauth/token/.\n\
  docs: https://pdfbetter.com/auth.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/pdfbetter-com/authentication/pdfbetter-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- PDF
- Editor
- Automation
---
