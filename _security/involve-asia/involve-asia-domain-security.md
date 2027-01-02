---
api_specs:
- filename: involve-asia-auth-api-openapi.yml
  format: yaml
  label: Involve Asia Auth API
  slug: involve-asia-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/involve-asia/openapi/involve-asia-auth-api-openapi.yml
- filename: involve-asia-campaigns-api-openapi.yml
  format: yaml
  label: Involve Asia Campaigns API
  slug: involve-asia-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/involve-asia/openapi/involve-asia-campaigns-api-openapi.yml
- filename: involve-asia-conversions-api-openapi.yml
  format: yaml
  label: Involve Asia Conversions API
  slug: involve-asia-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/involve-asia/openapi/involve-asia-conversions-api-openapi.yml
- filename: involve-asia-deeplink-api-openapi.yml
  format: yaml
  label: Involve Asia Deeplink API
  slug: involve-asia-deeplink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/involve-asia/openapi/involve-asia-deeplink-api-openapi.yml
- filename: involve-asia-offers-api-openapi.yml
  format: yaml
  label: Involve Asia Offers API
  slug: involve-asia-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/involve-asia/openapi/involve-asia-offers-api-openapi.yml
- filename: involve-asia-shopee-api-openapi.yml
  format: yaml
  label: Involve Asia Shopee API
  slug: involve-asia-shopee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/involve-asia/openapi/involve-asia-shopee-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: involve.asia
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Mar 10 04:41:16 2027 GMT
  host: involve.asia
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
- cert_expires: Jan 19 15:15:14 2027 GMT
  host: api.involve.asia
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Involve Asia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Involve Asia, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Involve Asia
provider_slug: involve-asia
slug: involve-asia-domain-security
source_filename: involve-asia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: involve.asia\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 04:41:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.involve.asia\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:15:14 2027 GMT\n  hsts: false\ndomains:\n- domain: involve.asia\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/involve-asia/security/involve-asia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Affiliate Marketing
- Performance Marketing
- Partnership Marketing
- Publishers
- Creators
- Conversion
- Deep Links
- Commissions
- E-Commerce
- Southeast Asia
- Shopee
- Company
---
