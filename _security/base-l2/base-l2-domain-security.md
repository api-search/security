---
api_specs:
- filename: base-l2-json-rpc-api-openapi.yml
  format: yaml
  label: Base JSON-RPC API
  slug: base-l2-json-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-l2/openapi/base-l2-json-rpc-api-openapi.yml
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
  domain: base.org
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Feb 17 10:33:24 2027 GMT
  host: www.base.org
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 10:42:09 2027 GMT
  host: docs.base.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 10:33:24 2027 GMT
  host: mainnet.base.org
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
name: Base Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Base, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Base
provider_slug: base-l2
slug: base-l2-domain-security
source_filename: base-l2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.base.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 10:33:24 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.base.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:42:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mainnet.base.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 10:33:24 2027 GMT\n  hsts: null\ndomains:\n- domain: base.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - slack\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n \
  \ bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/base-l2/security/base-l2-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Layer 2
- Ethereum
- OP Stack
- Superchain
- JSON-RPC
- Smart Wallet
- Bridge
- Base
---
