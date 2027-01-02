---
api_specs:
- filename: coil-trade-access-keys-api-openapi.yml
  format: yaml
  label: Coil Access & Keys API
  slug: coil-trade-access-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coil-trade/openapi/coil-trade-access-keys-api-openapi.yml
- filename: coil-trade-change-detection-api-openapi.yml
  format: yaml
  label: Coil Change Detection API
  slug: coil-trade-change-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coil-trade/openapi/coil-trade-change-detection-api-openapi.yml
- filename: coil-trade-coil-live-api-openapi.yml
  format: yaml
  label: Coil Coil Live API
  slug: coil-trade-coil-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coil-trade/openapi/coil-trade-coil-live-api-openapi.yml
- filename: coil-trade-market-data-api-openapi.yml
  format: yaml
  label: Coil Market Data API
  slug: coil-trade-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coil-trade/openapi/coil-trade-market-data-api-openapi.yml
- filename: coil-trade-paid-reads-api-openapi.yml
  format: yaml
  label: Coil Paid reads API
  slug: coil-trade-paid-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coil-trade/openapi/coil-trade-paid-reads-api-openapi.yml
- filename: coil-trade-research-api-openapi.yml
  format: yaml
  label: Coil Research API
  slug: coil-trade-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coil-trade/openapi/coil-trade-research-api-openapi.yml
- filename: coil-trade-verification-api-openapi.yml
  format: yaml
  label: Coil Verification API
  slug: coil-trade-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coil-trade/openapi/coil-trade-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: coil.trade
    published: true
  dnssec: true
  dnssec_validated: true
  domain: coil.trade
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  7 23:24:57 2027 GMT
  host: coil.trade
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Coil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Coil
provider_slug: coil-trade
slug: coil-trade-domain-security
source_filename: coil-trade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coil.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:24:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: coil.trade\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: coil.trade\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/coil-trade/security/coil-trade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Artificial Intelligence
- Stock-Scanner
- Real-Time Data
- Trading
---
