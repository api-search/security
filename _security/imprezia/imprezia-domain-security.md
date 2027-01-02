---
api_specs:
- filename: imprezia-openapi-generated.yml
  format: yaml
  label: Imprezia API
  slug: imprezia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprezia/openapi/_ae-authored/imprezia-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: imprezia.ai
  spf: true
hosts:
- cert_expires: Feb 24 03:53:56 2027 GMT
  host: imprezia.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Imprezia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imprezia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Imprezia
provider_slug: imprezia
slug: imprezia-domain-security
source_filename: imprezia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imprezia.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:53:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: imprezia.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imprezia/security/imprezia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Monetization
- Intent Exchange
- Platform
- Developers
- DSP
---
