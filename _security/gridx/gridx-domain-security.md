---
api_specs:
- filename: gridx-authentication-api-openapi.yml
  format: yaml
  label: GridX Authentication API
  slug: gridx-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridx/openapi/gridx-authentication-api-openapi.yml
- filename: gridx-customer-api-openapi.yml
  format: yaml
  label: GridX Customer API
  slug: gridx-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridx/openapi/gridx-customer-api-openapi.yml
- filename: gridx-openadr-api-openapi.yml
  format: yaml
  label: GridX OpenADR API
  slug: gridx-openadr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridx/openapi/gridx-openadr-api-openapi.yml
- filename: gridx-pricing-api-openapi.yml
  format: yaml
  label: GridX Pricing API
  slug: gridx-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridx/openapi/gridx-pricing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gridx.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - postman
  - slack
hosts:
- cert_expires: Feb 11 20:14:41 2027 GMT
  host: www.gridx.com
  hsts: false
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
- cert_expires: Jun  8 16:31:05 2027 GMT
  host: api-calculate-docs.gridx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: pge-pe-api.gridx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GridX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GridX, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GridX
provider_slug: gridx
slug: gridx-domain-security
source_filename: gridx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gridx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 20:14:41 2027 GMT\n  hsts: false\n- host: api-calculate-docs.gridx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 16:31:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pge-pe-api.gridx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: gridx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gridx/security/gridx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Utilities
- Rate Engine
- Billing
- Rate Analytics
---
