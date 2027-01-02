---
anonymous_access: false
api_key_in: []
api_specs:
- filename: capytoolkit-com-audit-api-openapi.yml
  format: yaml
  label: CapyToolkit Audit API
  slug: capytoolkit-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-audit-api-openapi.yml
- filename: capytoolkit-com-brand-kit-api-openapi.yml
  format: yaml
  label: CapyToolkit Brand Kit API
  slug: capytoolkit-com-brand-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-brand-kit-api-openapi.yml
- filename: capytoolkit-com-capture-api-openapi.yml
  format: yaml
  label: CapyToolkit Capture API
  slug: capytoolkit-com-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-capture-api-openapi.yml
- filename: capytoolkit-com-company-api-openapi.yml
  format: yaml
  label: CapyToolkit Company API
  slug: capytoolkit-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-company-api-openapi.yml
- filename: capytoolkit-com-company-profile-api-openapi.yml
  format: yaml
  label: CapyToolkit Company Profile API
  slug: capytoolkit-com-company-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-company-profile-api-openapi.yml
- filename: capytoolkit-com-epr-api-openapi.yml
  format: yaml
  label: CapyToolkit Epr API
  slug: capytoolkit-com-epr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-epr-api-openapi.yml
- filename: capytoolkit-com-eu-tenders-api-openapi.yml
  format: yaml
  label: CapyToolkit Eu Tenders API
  slug: capytoolkit-com-eu-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-eu-tenders-api-openapi.yml
- filename: capytoolkit-com-pay-transparency-api-openapi.yml
  format: yaml
  label: CapyToolkit Pay Transparency API
  slug: capytoolkit-com-pay-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-pay-transparency-api-openapi.yml
- filename: capytoolkit-com-pdf-accessibility-api-openapi.yml
  format: yaml
  label: CapyToolkit Pdf Accessibility API
  slug: capytoolkit-com-pdf-accessibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-pdf-accessibility-api-openapi.yml
- filename: capytoolkit-com-pdf-api-openapi.yml
  format: yaml
  label: CapyToolkit PDF API
  slug: capytoolkit-com-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-pdf-api-openapi.yml
- filename: capytoolkit-com-permits-api-openapi.yml
  format: yaml
  label: CapyToolkit Permits API
  slug: capytoolkit-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-permits-api-openapi.yml
- filename: capytoolkit-com-ppwr-api-openapi.yml
  format: yaml
  label: CapyToolkit Ppwr API
  slug: capytoolkit-com-ppwr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-ppwr-api-openapi.yml
- filename: capytoolkit-com-recall-api-openapi.yml
  format: yaml
  label: CapyToolkit Recall API
  slug: capytoolkit-com-recall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-recall-api-openapi.yml
- filename: capytoolkit-com-score-api-openapi.yml
  format: yaml
  label: CapyToolkit Score API
  slug: capytoolkit-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-score-api-openapi.yml
- filename: capytoolkit-com-seo-api-openapi.yml
  format: yaml
  label: CapyToolkit Seo API
  slug: capytoolkit-com-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capytoolkit-com/openapi/capytoolkit-com-seo-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CapyToolkit Authentication
name_suffix: Authentication
oauth_flows: []
overview: CapyToolkit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CapyToolkit
provider_slug: capytoolkit-com
scheme_count: 1
schemes:
- declared_in_spec: false
  description: '"The API takes a key in the x-proxy-key header. Keys are issued by the vendor and are supplied to the partner marketplaces for metered calls; a direct key is available on request."'
  header: x-proxy-key
  in: header
  name: x-proxy-key
  type: apiKey
slug: capytoolkit-com-authentication
source_filename: capytoolkit-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: CapyToolkit authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://api-market.capytoolkit.com/pricing\ndocs: https://api-market.capytoolkit.com/pricing\nschemes:\n- name: x-proxy-key\n  type: apiKey\n  in: header\n  header: x-proxy-key\n  description: '\"The API takes a key in the x-proxy-key header. Keys are issued by the vendor and are supplied to the partner marketplaces for metered calls; a direct key is available on request.\"'\n  declared_in_spec: false\nprobed:\n- url: https://api-market.capytoolkit.com/health\n  method: GET\n  status: 401\n  body_excerpt: '{\"error\":{\"type\":\"unauthorized\",\"message\":\"The x-proxy-key header is missing or wrong.\"}}'\nnote: The published OpenAPI declares no securitySchemes; the scheme is documented only on the pricing page and confirmed by the documented free GET /health check returning 401 without a key.\n"
source_yaml_url: https://artifacts.apis.io/capytoolkit-com/authentication/capytoolkit-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Company Data
- Compliance
- Web Audits
- PDF
- Data Extraction
- SEO
- Developer Tools
---
