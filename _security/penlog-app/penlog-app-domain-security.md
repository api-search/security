---
api_specs:
- filename: penlog-app-openapi-generated.yml
  format: yaml
  label: Penlog API
  slug: penlog-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penlog-app/openapi/_ae-authored/penlog-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: penlog.app
  spf: true
hosts:
- cert_expires: Jan 21 20:23:50 2027 GMT
  host: penlog.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Penlog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Penlog, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Penlog
provider_slug: penlog-app
slug: penlog-app-domain-security
source_filename: penlog-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: penlog.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:23:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: penlog.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/penlog-app/security/penlog-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Productivity
- Journaling
- iOS
---
