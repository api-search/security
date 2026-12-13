---
api_specs:
- filename: graymeta-openapi-generated.yml
  format: yaml
  label: Graymeta API
  slug: graymeta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graymeta/openapi/_ae-authored/graymeta-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "acm-validations.aws"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 128 issue "godaddy.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: graymeta.com
  spf: true
hosts:
- cert_expires: Jan 25 15:18:06 2027 GMT
  host: graymeta.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Graymeta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Graymeta, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Graymeta
provider_slug: graymeta
slug: graymeta-domain-security
source_filename: graymeta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: graymeta.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:18:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: graymeta.com\n  dnssec: false\n  caa:\n  - 0 issue \"acm-validations.aws\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 128 issue \"godaddy.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/graymeta/security/graymeta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video Quality Control
- Content Analysis
- Version Comparison
- Videotape Digitization
- Media Preservation
- Broadcast
- Post‑Production
---
