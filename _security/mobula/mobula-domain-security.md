---
api_specs:
- filename: mobula-market-api-openapi.yml
  format: yaml
  label: Mobula Market API
  slug: mobula-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobula/openapi/mobula-market-api-openapi.yml
- filename: mobula-metadata-api-openapi.yml
  format: yaml
  label: Mobula Metadata API
  slug: mobula-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobula/openapi/mobula-metadata-api-openapi.yml
- filename: mobula-search-api-openapi.yml
  format: yaml
  label: Mobula Search API
  slug: mobula-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobula/openapi/mobula-search-api-openapi.yml
- filename: mobula-wallet-api-openapi.yml
  format: yaml
  label: Mobula Wallet API
  slug: mobula-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobula/openapi/mobula-wallet-api-openapi.yml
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
  domain: mobula.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 15:02:16 2027 GMT
  host: mobula.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:26:27 2027 GMT
  host: docs.mobula.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 23 14:16:45 2027 GMT
  host: api.mobula.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mobula Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mobula, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mobula
provider_slug: mobula
slug: mobula-domain-security
source_filename: mobula-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mobula.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 15:02:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mobula.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:26:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mobula.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 14:16:45 2027 GMT\n  hsts: false\ndomains:\n- domain: mobula.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mobula/security/mobula-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Web3
- Market Data
- Blockchain
- Wallets
- Real-Time
---
