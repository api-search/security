---
api_specs:
- filename: xauconnect-com-analytics-api-openapi.yml
  format: yaml
  label: XAUConnect Analytics API
  slug: xauconnect-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xauconnect-com/openapi/xauconnect-com-analytics-api-openapi.yml
- filename: xauconnect-com-cross-chain-api-openapi.yml
  format: yaml
  label: XAUConnect Cross Chain API
  slug: xauconnect-com-cross-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xauconnect-com/openapi/xauconnect-com-cross-chain-api-openapi.yml
- filename: xauconnect-com-meta-api-openapi.yml
  format: yaml
  label: XAUConnect Meta API
  slug: xauconnect-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xauconnect-com/openapi/xauconnect-com-meta-api-openapi.yml
- filename: xauconnect-com-swap-api-openapi.yml
  format: yaml
  label: XAUConnect Swap API
  slug: xauconnect-com-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xauconnect-com/openapi/xauconnect-com-swap-api-openapi.yml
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
  domain: xauconnect.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 17:36:19 2027 GMT
  host: xauconnect.com
  hsts: null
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
name: XAUConnect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XAUConnect, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: XAUConnect
provider_slug: xauconnect-com
slug: xauconnect-com-domain-security
source_filename: xauconnect-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xauconnect.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 17:36:19 2027 GMT\n  hsts: null\ndomains:\n- domain: xauconnect.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xauconnect-com/security/xauconnect-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Fintech
- DeFi
- Blockchain
- Token Launch
- Solana
---
