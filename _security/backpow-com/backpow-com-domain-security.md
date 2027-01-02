---
api_specs:
- filename: backpow-com-coin-oracle-api-openapi.yml
  format: yaml
  label: BackPoW Coin Oracle API
  slug: backpow-com-coin-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpow-com/openapi/backpow-com-coin-oracle-api-openapi.yml
- filename: backpow-com-coins-api-openapi.yml
  format: yaml
  label: BackPoW Coins API
  slug: backpow-com-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpow-com/openapi/backpow-com-coins-api-openapi.yml
- filename: backpow-com-cost-of-production-api-openapi.yml
  format: yaml
  label: BackPoW Cost Of Production API
  slug: backpow-com-cost-of-production-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpow-com/openapi/backpow-com-cost-of-production-api-openapi.yml
- filename: backpow-com-hardware-api-openapi.yml
  format: yaml
  label: BackPoW Hardware API
  slug: backpow-com-hardware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpow-com/openapi/backpow-com-hardware-api-openapi.yml
- filename: backpow-com-news-api-openapi.yml
  format: yaml
  label: BackPoW News API
  slug: backpow-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpow-com/openapi/backpow-com-news-api-openapi.yml
- filename: backpow-com-solo-mining-odds-api-openapi.yml
  format: yaml
  label: BackPoW Solo Mining Odds API
  slug: backpow-com-solo-mining-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backpow-com/openapi/backpow-com-solo-mining-odds-api-openapi.yml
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
  domain: backpow.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 02:54:59 2027 GMT
  host: backpow.com
  hsts: false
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
- cert_expires: Feb 13 10:38:40 2027 GMT
  host: mcp.backpow.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BackPoW Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BackPoW, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: BackPoW
provider_slug: backpow-com
slug: backpow-com-domain-security
source_filename: backpow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: backpow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 02:54:59 2027 GMT\n  hsts: false\n- host: mcp.backpow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 10:38:40 2027 GMT\n  hsts: null\ndomains:\n- domain: backpow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/backpow-com/security/backpow-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Cryptocurrency
- Mining
- Proof of Work
- Data
---
