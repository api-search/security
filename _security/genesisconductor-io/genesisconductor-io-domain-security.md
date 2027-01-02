---
api_specs:
- filename: genesisconductor-io-openapi-generated.yml
  format: yaml
  label: Genesis Conductor API
  slug: genesisconductor-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesisconductor-io/openapi/_ae-authored/genesisconductor-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: genesisconductor.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - hubspot
  - notion
  - openai
  - postman
hosts:
- cert_expires: Feb 15 04:44:20 2027 GMT
  host: genesisconductor.io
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
- cert_expires: Feb 13 19:44:41 2027 GMT
  host: api.genesisconductor.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Genesis Conductor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Genesis Conductor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Genesis Conductor
provider_slug: genesisconductor-io
slug: genesisconductor-io-domain-security
source_filename: genesisconductor-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: genesisconductor.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:44:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.genesisconductor.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 19:44:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: genesisconductor.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - hubspot\n  - notion\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genesisconductor-io/security/genesisconductor-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Software-as-a-Service
- LLM
- Orchestration
- Diamondnode
- Company
---
