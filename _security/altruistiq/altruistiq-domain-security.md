---
api_specs:
- filename: altruistiq-export-api-openapi.yml
  format: yaml
  label: Altruistiq Export API
  slug: altruistiq-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altruistiq/openapi/altruistiq-export-api-openapi.yml
- filename: altruistiq-facility-api-openapi.yml
  format: yaml
  label: Altruistiq Facility API
  slug: altruistiq-facility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altruistiq/openapi/altruistiq-facility-api-openapi.yml
- filename: altruistiq-location-api-openapi.yml
  format: yaml
  label: Altruistiq Location API
  slug: altruistiq-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altruistiq/openapi/altruistiq-location-api-openapi.yml
- filename: altruistiq-organization-api-openapi.yml
  format: yaml
  label: Altruistiq Organization API
  slug: altruistiq-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altruistiq/openapi/altruistiq-organization-api-openapi.yml
- filename: altruistiq-product-api-openapi.yml
  format: yaml
  label: Altruistiq Product API
  slug: altruistiq-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altruistiq/openapi/altruistiq-product-api-openapi.yml
- filename: altruistiq-product-structure-api-openapi.yml
  format: yaml
  label: Altruistiq Product structure API
  slug: altruistiq-product-structure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altruistiq/openapi/altruistiq-product-structure-api-openapi.yml
- filename: altruistiq-product-structure-inputs-api-openapi.yml
  format: yaml
  label: Altruistiq Product structure inputs API
  slug: altruistiq-product-structure-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altruistiq/openapi/altruistiq-product-structure-inputs-api-openapi.yml
- filename: altruistiq-security-api-openapi.yml
  format: yaml
  label: Altruistiq Security API
  slug: altruistiq-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altruistiq/openapi/altruistiq-security-api-openapi.yml
- filename: altruistiq-data-source-api-openapi.yml
  format: yaml
  label: Altruistiq Data Source API
  slug: altruistiq-data-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altruistiq/openapi/altruistiq-data-source-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: altruistiq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan 27 06:18:36 2027 GMT
  host: www.altruistiq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: docs.altruistiq.com
  https: false
  https_record:
    present: false
- cert_expires: Jan 16 19:55:34 2027 GMT
  host: app.altruistiq.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Altruistiq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Altruistiq, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Altruistiq
provider_slug: altruistiq
slug: altruistiq-domain-security
source_filename: altruistiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.altruistiq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 06:18:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.altruistiq.com\n  https_record:\n    present: false\n  https: false\n- host: app.altruistiq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 19:55:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: altruistiq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/altruistiq/security/altruistiq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sustainability
- Climate
- Carbon Accounting
- Emissions
- Greenhouse Gas
- Scope 3
- Product Carbon Footprint
- Corporate Carbon Footprint
- Supply Chain
- Consumer Packaged Goods
- Food and Beverage
- ESG
- CSRD
- SBTi
- PACT
- Sustainability Intelligence
---
