---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pdfgate-com-openapi-generated.yml
  format: yaml
  label: PDFGate API
  slug: pdfgate-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfgate-com/openapi/_ae-authored/pdfgate-com-openapi-generated.yml
auth_types: []
description: Authentication for PDFGate API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PDFGate Authentication
name_suffix: Authentication
oauth_flows: []
overview: PDFGate declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PDFGate
provider_slug: pdfgate-com
scheme_count: 1
schemes:
- evidence: '-H "Authorization: Bearer YOUR_API_KEY"'
  header: Authorization
  how_to_obtain: Provide your API key as a Bearer token in the Authorization header.
  location: header
  name: Bearer token
  type: http-bearer
slug: pdfgate-com-authentication
source_filename: pdfgate-com-authentication.yml
source_heading: Authentication Profile
source_url: https://pdfgate.com/api/digital-signature
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pdfgate.com/api/digital-signature\nsources:\n- https://pdfgate.com/api/digital-signature\n- https://pdfgate.com/guides/digital-signature/getting-started\ndescription: Authentication for PDFGate API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: '-H \"Authorization: Bearer YOUR_API_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Provide your API key as a Bearer token in the Authorization header.\ndocs: https://pdfgate.com/api/digital-signature\n"
source_yaml_url: https://artifacts.apis.io/pdfgate-com/authentication/pdfgate-com-authentication.yml
summary_line: 1 scheme
tags:
- PDF
- Documents
- Signature
- Conversion
---
