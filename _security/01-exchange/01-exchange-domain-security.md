---
api_specs:
- filename: 01-exchange-openapi-generated.yml
  format: yaml
  label: 01 Exchange API
  slug: 01-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01-exchange/openapi/_ae-authored/01-exchange-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: 01.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 08:18:41 2027 GMT
  host: 01.xyz
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 01 Exchange Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 01 Exchange, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: 01 Exchange
provider_slug: 01-exchange
slug: 01-exchange-domain-security
source_filename: 01-exchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 01.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:18:41 2027 GMT\n  hsts: null\ndomains:\n- domain: 01.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/01-exchange/security/01-exchange-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Web3
- Decentralized Finance
- Solana
- Derivatives
- Perpetual Futures
- Decentralized Exchange
- Blockchain
- Cryptocurrency
---
