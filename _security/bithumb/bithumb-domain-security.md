---
api_specs:
- filename: bithumb-account-api-openapi.yml
  format: yaml
  label: Bithumb Account API
  slug: bithumb-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithumb/openapi/bithumb-account-api-openapi.yml
- filename: bithumb-general-api-openapi.yml
  format: yaml
  label: Bithumb General API
  slug: bithumb-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithumb/openapi/bithumb-general-api-openapi.yml
- filename: bithumb-market-data-api-openapi.yml
  format: yaml
  label: Bithumb Market Data API
  slug: bithumb-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithumb/openapi/bithumb-market-data-api-openapi.yml
- filename: bithumb-spot-trading-api-openapi.yml
  format: yaml
  label: Bithumb Spot Trading API
  slug: bithumb-spot-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithumb/openapi/bithumb-spot-trading-api-openapi.yml
- filename: bithumb-wallet-api-openapi.yml
  format: yaml
  label: Bithumb Wallet API
  slug: bithumb-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithumb/openapi/bithumb-wallet-api-openapi.yml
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
  domain: bithumb.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: www.bithumb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 14:33:37 2027 GMT
  host: apidocs.bithumb.com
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
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: pubwss.bithumb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bithumb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bithumb, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bithumb
provider_slug: bithumb
slug: bithumb-domain-security
source_filename: bithumb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bithumb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: false\n- host: apidocs.bithumb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 14:33:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pubwss.bithumb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bithumb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bithumb/security/bithumb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Exchange
- Trading
- South Korea
- KRW
- Bitcoin
- Market Data
- WebSocket
---
