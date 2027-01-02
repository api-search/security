---
api_specs:
- filename: aztecprotocol-aztecprotocol-api-api-openapi.yml
  format: yaml
  label: Aztecprotocol Aztecprotocol API
  slug: aztecprotocol-aztecprotocol-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aztecprotocol/openapi/aztecprotocol-aztecprotocol-api-api-openapi.yml
- filename: aztecprotocol-status-api-openapi.yml
  format: yaml
  label: Aztecprotocol Status API
  slug: aztecprotocol-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aztecprotocol/openapi/aztecprotocol-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: aztec.network
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: aztec.network
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 11:53:43 2027 GMT
  host: docs.aztec.network
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: install.aztec.network
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aztecprotocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aztecprotocol, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Aztecprotocol
provider_slug: aztecprotocol
slug: aztecprotocol-domain-security
source_filename: aztecprotocol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aztec.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.aztec.network\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 11:53:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: install.aztec.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: aztec.network\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aztecprotocol/security/aztecprotocol-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Privacy
- ZK-Rollup
- Ethereum
- Decentralized
---
