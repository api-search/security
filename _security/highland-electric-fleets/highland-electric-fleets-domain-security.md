---
api_specs:
- filename: highland-electric-fleets-openapi.yml
  format: yaml
  label: Highland Fleets API
  slug: highland-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highland-electric-fleets/openapi/highland-electric-fleets-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: true
  domain: hiive.com
  spf: true
hosts:
- cert_expires: Feb 11 19:00:05 2027 GMT
  host: www.hiive.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Highland Electric Fleets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Highland Electric Fleets, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Highland Electric Fleets
provider_slug: highland-electric-fleets
slug: highland-electric-fleets-domain-security
source_filename: highland-electric-fleets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hiive.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 19:00:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hiive.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/highland-electric-fleets/security/highland-electric-fleets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Electric Vehicles
- Fleet Management
- Education
- Clean Energy
---
