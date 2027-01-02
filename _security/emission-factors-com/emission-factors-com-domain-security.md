---
api_specs:
- filename: emission-factors-com-bulk-api-openapi.yml
  format: yaml
  label: emission-factors-com Bulk API
  slug: emission-factors-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-bulk-api-openapi.yml
- filename: emission-factors-com-calculate-api-openapi.yml
  format: yaml
  label: emission-factors-com Calculate API
  slug: emission-factors-com-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-calculate-api-openapi.yml
- filename: emission-factors-com-cleanest-hours-api-openapi.yml
  format: yaml
  label: emission-factors-com Cleanest Hours API
  slug: emission-factors-com-cleanest-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-cleanest-hours-api-openapi.yml
- filename: emission-factors-com-compare-api-openapi.yml
  format: yaml
  label: emission-factors-com Compare API
  slug: emission-factors-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-compare-api-openapi.yml
- filename: emission-factors-com-fuel-emissions-api-openapi.yml
  format: yaml
  label: emission-factors-com Fuel Emissions API
  slug: emission-factors-com-fuel-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-fuel-emissions-api-openapi.yml
- filename: emission-factors-com-health-api-openapi.yml
  format: yaml
  label: emission-factors-com Health API
  slug: emission-factors-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-health-api-openapi.yml
- filename: emission-factors-com-intensity-api-openapi.yml
  format: yaml
  label: emission-factors-com Intensity API
  slug: emission-factors-com-intensity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-intensity-api-openapi.yml
- filename: emission-factors-com-lookup-api-openapi.yml
  format: yaml
  label: emission-factors-com Lookup API
  slug: emission-factors-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-lookup-api-openapi.yml
- filename: emission-factors-com-mcp-api-openapi.yml
  format: yaml
  label: emission-factors-com MCP API
  slug: emission-factors-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-mcp-api-openapi.yml
- filename: emission-factors-com-methodology-api-openapi.yml
  format: yaml
  label: emission-factors-com Methodology API
  slug: emission-factors-com-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-methodology-api-openapi.yml
- filename: emission-factors-com-openapi-json-api-openapi.yml
  format: yaml
  label: emission-factors-com Openapi.json API
  slug: emission-factors-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-openapi-json-api-openapi.yml
- filename: emission-factors-com-plant-emissions-api-openapi.yml
  format: yaml
  label: emission-factors-com Plant Emissions API
  slug: emission-factors-com-plant-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-plant-emissions-api-openapi.yml
- filename: emission-factors-com-rate-api-openapi.yml
  format: yaml
  label: emission-factors-com Rate API
  slug: emission-factors-com-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-rate-api-openapi.yml
- filename: emission-factors-com-status-api-openapi.yml
  format: yaml
  label: emission-factors-com Status API
  slug: emission-factors-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-status-api-openapi.yml
- filename: emission-factors-com-utility-rate-api-openapi.yml
  format: yaml
  label: emission-factors-com Utility Rate API
  slug: emission-factors-com-utility-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emission-factors-com/openapi/emission-factors-com-utility-rate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: emission-factors.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 11:53:04 2027 GMT
  host: emission-factors.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: emission-factors-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for emission-factors-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: emission-factors-com
provider_slug: emission-factors-com
slug: emission-factors-com-domain-security
source_filename: emission-factors-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emission-factors.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:53:04 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: emission-factors.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emission-factors-com/security/emission-factors-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Emission
- Carbon
- Energy
- Sustainability
---
