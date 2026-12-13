---
api_specs:
- filename: tbit-app-openapi-generated.yml
  format: yaml
  label: TBit API
  slug: tbit-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tbit-app/openapi/_ae-authored/tbit-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: tbit.app
  spf: true
hosts:
- cert_expires: Feb 10 20:48:38 2027 GMT
  host: tbit.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TBit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TBit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TBit
provider_slug: tbit-app
slug: tbit-app-domain-security
source_filename: tbit-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tbit.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:48:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tbit.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tbit-app/security/tbit-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sales Platform
- AI Agents
- Payments
- CRM
- Catalog
- Calendar
- Integration
---
