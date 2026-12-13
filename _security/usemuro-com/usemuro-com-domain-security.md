---
api_specs:
- filename: usemuro-com-openapi-generated.yml
  format: yaml
  label: Muro API
  slug: usemuro-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemuro-com/openapi/_ae-authored/usemuro-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: usemuro.com
  spf: true
hosts:
- cert_expires: Feb 10 12:00:49 2027 GMT
  host: usemuro.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Muro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Muro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Muro
provider_slug: usemuro-com
slug: usemuro-com-domain-security
source_filename: usemuro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usemuro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:00:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usemuro.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usemuro-com/security/usemuro-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Paint
- Visualizer
- Colors
- Developers
---
