---
api_specs:
- filename: betsolutions-player-api-openapi.yml
  format: yaml
  label: BetSolutions Player API
  slug: betsolutions-player-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betsolutions/openapi/betsolutions-player-api-openapi.yml
- filename: betsolutions-transfer-wallet-api-openapi.yml
  format: yaml
  label: BetSolutions Transfer Wallet API
  slug: betsolutions-transfer-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betsolutions/openapi/betsolutions-transfer-wallet-api-openapi.yml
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
  domain: betsolutions.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 00:44:10 2027 GMT
  host: betsolutions.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 00:44:10 2027 GMT
  host: docs.betsolutions.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 00:44:10 2027 GMT
  host: api.betsolutions.com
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
name: BetSolutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BetSolutions, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BetSolutions
provider_slug: betsolutions
slug: betsolutions-domain-security
source_filename: betsolutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: betsolutions.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:44:10 2027 GMT\n  hsts: false\n- host: docs.betsolutions.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:44:10 2027 GMT\n  hsts: false\n- host: api.betsolutions.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:44:10 2027 GMT\n  hsts: null\ndomains:\n- domain: betsolutions.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/betsolutions/security/betsolutions-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Betting
- Casinos
- Gaming
- Gambling
- Slots
- Sports Betting
---
