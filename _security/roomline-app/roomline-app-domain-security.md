---
api_specs:
- filename: roomline-app-openapi-generated.yml
  format: yaml
  label: Roomline API
  slug: roomline-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomline-app/openapi/_ae-authored/roomline-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: roomline.app
  spf: true
hosts:
- cert_expires: Feb  7 11:51:12 2027 GMT
  host: roomline.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Roomline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roomline, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Roomline
provider_slug: roomline-app
slug: roomline-app-domain-security
source_filename: roomline-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roomline.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:51:12 2027 GMT\n  hsts: false\ndomains:\n- domain: roomline.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roomline-app/security/roomline-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Tenant Screening
- Commercial Property
- AI Assistant
---
