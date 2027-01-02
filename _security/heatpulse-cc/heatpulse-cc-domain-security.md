---
api_specs:
- filename: heatpulse-cc-events-api-openapi.yml
  format: yaml
  label: HeatPulse Events API
  slug: heatpulse-cc-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpulse-cc/openapi/heatpulse-cc-events-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: heatpulse.cc
    published: true
  dnssec: true
  dnssec_validated: true
  domain: heatpulse.cc
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 21:49:37 2027 GMT
  host: heatpulse.cc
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HeatPulse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HeatPulse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: HeatPulse
provider_slug: heatpulse-cc
slug: heatpulse-cc-domain-security
source_filename: heatpulse-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heatpulse.cc\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:49:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: heatpulse.cc\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: heatpulse.cc\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/heatpulse-cc/security/heatpulse-cc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- News
- Aggregator
- Magazine
- Technology
- Company
---
