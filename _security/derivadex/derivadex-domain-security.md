---
api_specs:
- filename: derivadex-market-api-openapi.yml
  format: yaml
  label: DerivaDEX Market API
  slug: derivadex-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/derivadex/openapi/derivadex-market-api-openapi.yml
- filename: derivadex-stats-api-openapi.yml
  format: yaml
  label: DerivaDEX Stats API
  slug: derivadex-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/derivadex/openapi/derivadex-stats-api-openapi.yml
- filename: derivadex-system-api-openapi.yml
  format: yaml
  label: DerivaDEX System API
  slug: derivadex-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/derivadex/openapi/derivadex-system-api-openapi.yml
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
  domain: derivadex.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: derivadex.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 05:58:21 2027 GMT
  host: derivadex.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 24 12:41:32 2027 GMT
  host: docs.derivadex.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 25 05:58:21 2027 GMT
  host: exchange.derivadex.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DerivaDEX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DerivaDEX, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DerivaDEX
provider_slug: derivadex
slug: derivadex-domain-security
source_filename: derivadex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: derivadex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 05:58:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.derivadex.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 12:41:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: exchange.derivadex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 05:58:21 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: derivadex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: derivadex.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/derivadex/security/derivadex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Defi Derivatives
- Cryptocurrency
- Derivatives
- Perpetual Swaps
- Decentralized Exchange
- Trading
- Blockchain
- Market Data
- DeFi
---
