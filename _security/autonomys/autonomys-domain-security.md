---
api_specs:
- filename: autonomys-auto-drive-api-api-openapi.yml
  format: yaml
  label: Autonomys Auto Drive API
  slug: autonomys-auto-drive-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autonomys/openapi/autonomys-auto-drive-api-api-openapi.yml
- filename: autonomys-auto-drive-download-gateway-api-openapi.yml
  format: yaml
  label: Autonomys Auto Drive Download Gateway API
  slug: autonomys-auto-drive-download-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autonomys/openapi/autonomys-auto-drive-download-gateway-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: autonomys.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 05:18:41 2027 GMT
  host: www.autonomys.xyz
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
- cert_expires: Feb 12 22:13:41 2027 GMT
  host: develop.autonomys.xyz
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
- cert_expires: Feb 12 23:46:24 2027 GMT
  host: mainnet.auto-drive.autonomys.xyz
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
name: Autonomys Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autonomys, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Autonomys
provider_slug: autonomys
slug: autonomys-domain-security
source_filename: autonomys-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.autonomys.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 05:18:41 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: develop.autonomys.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:13:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mainnet.auto-drive.autonomys.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:46:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: autonomys.xyz\n  dnssec: false\n  dnssec_validated: false\n \
  \ caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autonomys/security/autonomys-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Blockchain
- Web3
- Decentralized Storage
- Storage
- AI Agents
- IPFS
- TypeScript SDK
---
