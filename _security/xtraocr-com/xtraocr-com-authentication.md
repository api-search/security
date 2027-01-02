---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xtraocr-com-documents-api-openapi.yml
  format: yaml
  label: xtra-ocr Documents API
  slug: xtraocr-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-documents-api-openapi.yml
- filename: xtraocr-com-healthz-api-openapi.yml
  format: yaml
  label: xtra-ocr Healthz API
  slug: xtraocr-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-healthz-api-openapi.yml
- filename: xtraocr-com-jobs-api-openapi.yml
  format: yaml
  label: xtra-ocr Jobs API
  slug: xtraocr-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-jobs-api-openapi.yml
- filename: xtraocr-com-pricing-api-openapi.yml
  format: yaml
  label: xtra-ocr Pricing API
  slug: xtraocr-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-pricing-api-openapi.yml
- filename: xtraocr-com-usage-api-openapi.yml
  format: yaml
  label: xtra-ocr Usage API
  slug: xtraocr-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xtraocr-com/openapi/xtraocr-com-usage-api-openapi.yml
auth_types:
- http-bearer
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: xtra-ocr Authentication
name_suffix: Authentication
oauth_flows: []
overview: xtra-ocr secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: xtra-ocr
provider_slug: xtraocr-com
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer $XTRA_KEY'
  header: Authorization
  how_to_obtain: Create an API key in the console; copy the shown key (e.g., xk_live_...).
  location: header
  name: Bearer
  type: http-bearer
slug: xtraocr-com-authentication
source_filename: xtraocr-com-authentication.yml
source_heading: Authentication Profile
source_url: https://xtraocr.com/guides/quickstart.md
source_yaml: "generated: '2026-12-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://xtraocr.com/guides/quickstart.md\nsources:\n- https://xtraocr.com/guides/quickstart.md\n- https://xtraocr.com/docs-quickstart\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer $XTRA_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the console; copy the shown key (e.g., xk_live_...).\ndocs: https://xtraocr.com/guides/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/xtraocr-com/authentication/xtraocr-com-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- OCR
- PDF
- Markdown
- Artificial Intelligence
- Software-as-a-Service
---
