---
api_specs:
- filename: supero-dev-openapi-generated.yml
  format: yaml
  label: Supero API
  slug: supero-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supero-dev/openapi/_ae-authored/supero-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: supero.dev
  spf: true
hosts:
- cert_expires: Jan 22 01:59:21 2027 GMT
  host: supero.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Supero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Supero, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Supero
provider_slug: supero-dev
slug: supero-dev-domain-security
source_filename: supero-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supero.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 01:59:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: supero.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supero-dev/security/supero-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Platform
- Multi-Tenant
- Backend
- Developers
---
