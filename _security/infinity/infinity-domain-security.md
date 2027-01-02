---
api_specs:
- filename: infinity-openapi-generated.yml
  format: yaml
  label: Infinity API
  slug: infinity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinity/openapi/_ae-authored/infinity-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: infinityapp.in
  spf: true
hosts:
- cert_expires: Jan 27 13:07:33 2027 GMT
  host: www.infinityapp.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Infinity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infinity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Infinity
provider_slug: infinity
slug: infinity-domain-security
source_filename: infinity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infinityapp.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:07:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: infinityapp.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infinity/security/infinity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Payments
- International
- Freelancers
- Startups
- Company
---
