---
api_specs:
- filename: vertov-app-openapi-generated.yml
  format: yaml
  label: Vertov API
  slug: vertov-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertov-app/openapi/_ae-authored/vertov-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: vertov.app
  spf: true
hosts:
- cert_expires: Feb 20 02:48:44 2027 GMT
  host: vertov.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vertov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vertov, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vertov
provider_slug: vertov-app
slug: vertov-app-domain-security
source_filename: vertov-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vertov.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 02:48:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vertov.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vertov-app/security/vertov-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Screen Recorder
- Artificial Intelligence
- Collaboration
- Video
---
