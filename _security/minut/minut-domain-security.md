---
api_specs:
- filename: minut-openapi-generated.yml
  format: yaml
  label: Minut API
  slug: minut-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minut/openapi/_ae-authored/minut-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: minut.com
  spf: true
hosts:
- cert_expires: Feb  9 14:33:16 2027 GMT
  host: www.minut.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Minut Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Minut, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Minut
provider_slug: minut
slug: minut-domain-security
source_filename: minut-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.minut.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:33:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: minut.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/minut/security/minut-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Property Management
- Smart Sensors
- Residential Buildings
- Guest Messaging
---
