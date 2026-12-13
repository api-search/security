---
api_specs:
- filename: strutterai-com-openapi-generated.yml
  format: yaml
  label: Strutter AI API
  slug: strutterai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strutterai-com/openapi/_ae-authored/strutterai-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: strutterai.com
  spf: true
hosts:
- cert_expires: Dec 31 09:46:02 2026 GMT
  host: strutterai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Strutter AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Strutter AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Strutter AI
provider_slug: strutterai-com
slug: strutterai-com-domain-security
source_filename: strutterai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: strutterai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 09:46:02 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: strutterai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/strutterai-com/security/strutterai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- RFP Management
- Artificial Intelligence
- Procurement
- Data Integration
---
