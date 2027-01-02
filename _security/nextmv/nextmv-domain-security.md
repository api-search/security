---
api_specs:
- filename: nextmv-openapi-generated.yml
  format: yaml
  label: Nextmv API
  slug: nextmv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextmv/openapi/_ae-authored/nextmv-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nextmv.io
  spf: true
hosts:
- cert_expires: Feb  4 17:43:15 2027 GMT
  host: www.nextmv.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nextmv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nextmv, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nextmv
provider_slug: nextmv
slug: nextmv-domain-security
source_filename: nextmv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nextmv.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:43:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nextmv.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nextmv/security/nextmv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Optimization
- Decision Intelligence
- SDK
---
