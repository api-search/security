---
api_specs:
- filename: climatiq-autopilot-api-openapi.yml
  format: yaml
  label: Climatiq Autopilot API
  slug: climatiq-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-autopilot-api-openapi.yml
- filename: climatiq-cbam-api-openapi.yml
  format: yaml
  label: Climatiq CBAM API
  slug: climatiq-cbam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-cbam-api-openapi.yml
- filename: climatiq-classifications-api-openapi.yml
  format: yaml
  label: Climatiq Classifications API
  slug: climatiq-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-classifications-api-openapi.yml
- filename: climatiq-computing-api-openapi.yml
  format: yaml
  label: Climatiq Computing API
  slug: climatiq-computing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-computing-api-openapi.yml
- filename: climatiq-energy-api-openapi.yml
  format: yaml
  label: Climatiq Energy API
  slug: climatiq-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-energy-api-openapi.yml
- filename: climatiq-estimate-api-openapi.yml
  format: yaml
  label: Climatiq Estimate API
  slug: climatiq-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-estimate-api-openapi.yml
- filename: climatiq-freight-api-openapi.yml
  format: yaml
  label: Climatiq Freight API
  slug: climatiq-freight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-freight-api-openapi.yml
- filename: climatiq-procurement-api-openapi.yml
  format: yaml
  label: Climatiq Procurement API
  slug: climatiq-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-procurement-api-openapi.yml
- filename: climatiq-reference-api-openapi.yml
  format: yaml
  label: Climatiq Reference API
  slug: climatiq-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-reference-api-openapi.yml
- filename: climatiq-search-api-openapi.yml
  format: yaml
  label: Climatiq Search API
  slug: climatiq-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-search-api-openapi.yml
- filename: climatiq-travel-api-openapi.yml
  format: yaml
  label: Climatiq Travel API
  slug: climatiq-travel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climatiq/openapi/climatiq-travel-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: climatiq.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  3 11:49:31 2027 GMT
  host: www.climatiq.io
  hsts: true
  hsts_max_age: 31557600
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
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: api.climatiq.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Climatiq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Climatiq, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: Climatiq
provider_slug: climatiq
slug: climatiq-domain-security
source_filename: climatiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.climatiq.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:49:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.climatiq.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: climatiq.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/climatiq/security/climatiq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Carbon Accounting
- Carbon Emissions
- Climate
- Energy
- Environment
- GHG Protocol
- Sustainability
---
