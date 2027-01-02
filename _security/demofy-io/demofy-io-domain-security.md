---
api_specs:
- filename: demofy-io-jobs-api-openapi.yml
  format: yaml
  label: Demofy Jobs API
  slug: demofy-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demofy-io/openapi/demofy-io-jobs-api-openapi.yml
- filename: demofy-io-voices-api-openapi.yml
  format: yaml
  label: Demofy Voices API
  slug: demofy-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demofy-io/openapi/demofy-io-voices-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: demofy.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  8 12:45:59 2027 GMT
  host: demofy.io
  hsts: true
  hsts_max_age: 63072000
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
name: Demofy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Demofy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Demofy
provider_slug: demofy-io
slug: demofy-io-domain-security
source_filename: demofy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: demofy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:45:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: demofy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/demofy-io/security/demofy-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Product Demos
- Video Generation
- Screen Recording
- AI Agents
- MCP
- Software-as-a-Service
- Marketing
---
