---
api_specs:
- filename: humanly-openapi-generated.yml
  format: yaml
  label: Humanly Gather API
  slug: gather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanly/openapi/_ae-authored/humanly-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: humanly.io
  spf: true
hosts:
- cert_expires: Feb 23 11:00:51 2027 GMT
  host: humanly.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Humanly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humanly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Humanly
provider_slug: humanly
slug: humanly-domain-security
source_filename: humanly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: humanly.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 11:00:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: humanly.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humanly/security/humanly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Recruiting
- Hiring
- Human Resources
- Artificial Intelligence
- Interviews
- Candidate Screening
---
