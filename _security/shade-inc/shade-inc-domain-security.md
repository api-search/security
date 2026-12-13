---
api_specs:
- filename: shade-inc-openapi-generated.yml
  format: yaml
  label: Shade API
  slug: shade-inc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shade-inc/openapi/_ae-authored/shade-inc-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shade.inc
  spf: true
hosts:
- cert_expires: Feb 19 23:35:31 2027 GMT
  host: shade.inc
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shade, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Shade
provider_slug: shade-inc
slug: shade-inc-domain-security
source_filename: shade-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shade.inc\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:35:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shade.inc\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shade-inc/security/shade-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud Storage
- Video Collaboration
- AI Search
- Media Management
---
