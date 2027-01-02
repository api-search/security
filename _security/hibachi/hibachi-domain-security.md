---
api_specs:
- filename: hibachi-capital-api-openapi.yml
  format: yaml
  label: Hibachi Capital API
  slug: hibachi-capital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hibachi/openapi/hibachi-capital-api-openapi.yml
- filename: hibachi-market-api-openapi.yml
  format: yaml
  label: Hibachi Market API
  slug: hibachi-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hibachi/openapi/hibachi-market-api-openapi.yml
- filename: hibachi-trade-api-openapi.yml
  format: yaml
  label: Hibachi Trade API
  slug: hibachi-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hibachi/openapi/hibachi-trade-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hibachi.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  7 07:25:55 2027 GMT
  host: hibachi.xyz
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 11 20:31:35 2027 GMT
  host: api-doc.hibachi.xyz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 07:25:55 2027 GMT
  host: api.hibachi.xyz
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hibachi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hibachi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present.'
provider_name: Hibachi
provider_slug: hibachi
slug: hibachi-domain-security
source_filename: hibachi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hibachi.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:25:55 2027 GMT\n  hsts: null\n- host: api-doc.hibachi.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 20:31:35 2027 GMT\n  hsts: false\n- host: api.hibachi.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:25:55 2027 GMT\n  hsts: null\ndomains:\n- domain: hibachi.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hibachi/security/hibachi-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- DeFi
- Cryptocurrency
- Exchange
- Perpetual Futures
- Trading
- Derivatives
- Stablecoins
- WebSocket
- Blockchain
- Real-Time
---
