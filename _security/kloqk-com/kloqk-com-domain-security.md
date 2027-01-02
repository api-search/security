---
api_specs:
- filename: kloqk-com-openapi.yml
  format: yaml
  label: Kloqk API
  slug: kloqk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kloqk-com/openapi/kloqk-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: kloqk.com
  spf: true
hosts:
- cert_expires: Feb 10 12:22:21 2027 GMT
  host: kloqk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kloqk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kloqk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kloqk
provider_slug: kloqk-com
slug: kloqk-com-domain-security
source_filename: kloqk-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kloqk.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:22:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kloqk.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kloqk-com/security/kloqk-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Time Tracking
- Time Clock
- Timesheets
- Scheduling
- Time Off
- Payroll
- Human Resources
- Workforce Management
- MCP
---
