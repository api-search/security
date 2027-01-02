---
api_specs:
- filename: cryptoetf-today-v1-openapi.json
  format: json
  label: CryptoETF API V1 API
  slug: cryptoetf-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptoetf-today/openapi/_original/cryptoetf-today-v1-openapi.json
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
      - http/1.1
      target: mcp.cryptoetf.today
    published: true
  dnssec: true
  dnssec_validated: true
  domain: cryptoetf.today
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 14:52:45 2027 GMT
  host: cryptoetf.today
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
- cert_expires: Feb 16 19:38:50 2027 GMT
  host: docs.cryptoetf.today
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
- cert_expires: Feb 16 19:38:50 2027 GMT
  host: api.cryptoetf.today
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CryptoETF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CryptoETF, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: CryptoETF
provider_slug: cryptoetf-today
slug: cryptoetf-today-domain-security
source_filename: cryptoetf-today-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cryptoetf.today\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 14:52:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cryptoetf.today\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:38:50 2027 GMT\n  hsts: false\n- host: api.cryptoetf.today\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:38:50 2027 GMT\n  hsts: false\ndomains:\n- domain: cryptoetf.today\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.cryptoetf.today\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/cryptoetf-today/security/cryptoetf-today-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- ETFs
- Market Data
- Analytics
- Finance
---
