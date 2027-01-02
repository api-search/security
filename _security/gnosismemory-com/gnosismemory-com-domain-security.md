---
api_specs:
- filename: gnosismemory-com-openapi-generated.yml
  format: yaml
  label: Gnosis Memory API
  slug: gnosismemory-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gnosismemory-com/openapi/_ae-authored/gnosismemory-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: gnosismemory.com
    published: true
  dnssec: true
  dnssec_validated: false
  domain: gnosismemory.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 22:18:13 2027 GMT
  host: gnosismemory.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gnosis Memory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gnosis Memory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Gnosis Memory
provider_slug: gnosismemory-com
slug: gnosismemory-com-domain-security
source_filename: gnosismemory-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gnosismemory.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:18:13 2027 GMT\n  hsts: false\ndomains:\n- domain: gnosismemory.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: gnosismemory.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/gnosismemory-com/security/gnosismemory-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Artificial Intelligence
- Memory
- Encryption
- Cross-Platform
- Developer Tools
- Company
---
