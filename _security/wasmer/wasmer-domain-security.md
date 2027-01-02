---
api_specs:
- filename: wasmer-graph-ql-api-openapi.yml
  format: yaml
  label: Wasmer Graph QL API
  slug: wasmer-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasmer/openapi/wasmer-graph-ql-api-openapi.yml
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
  domain: wasmer.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb 21 22:11:26 2027 GMT
  host: wasmer.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 15:16:12 2027 GMT
  host: docs.wasmer.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: registry.wasmer.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wasmer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wasmer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wasmer
provider_slug: wasmer
slug: wasmer-domain-security
source_filename: wasmer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wasmer.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:11:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.wasmer.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 15:16:12 2027 GMT\n  hsts: false\n- host: registry.wasmer.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: wasmer.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wasmer/security/wasmer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- WebAssembly
- Wasm
- Registry
- Edge
- Runtime
---
