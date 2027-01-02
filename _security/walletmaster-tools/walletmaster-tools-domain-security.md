---
api_specs:
- filename: walletmaster-tools-openapi-generated.yml
  format: yaml
  label: Wallet Master API
  slug: walletmaster-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletmaster-tools/openapi/_ae-authored/walletmaster-tools-openapi-generated.yml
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
  domain: walletmaster.tools
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 15:09:07 2027 GMT
  host: www.walletmaster.tools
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
- cert_expires: Feb 12 09:42:57 2027 GMT
  host: docs.walletmaster.tools
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 15:09:07 2027 GMT
  host: botapi.walletmaster.tools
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wallet Master Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wallet Master, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Wallet Master
provider_slug: walletmaster-tools
slug: walletmaster-tools-domain-security
source_filename: walletmaster-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.walletmaster.tools\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 15:09:07 2027 GMT\n  hsts: false\n- host: docs.walletmaster.tools\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:42:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: botapi.walletmaster.tools\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 15:09:07 2027 GMT\n  hsts: null\ndomains:\n- domain: walletmaster.tools\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/walletmaster-tools/security/walletmaster-tools-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Solana
- Wallets
- Cryptocurrency
- Analytics
---
