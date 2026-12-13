---
api_specs:
- filename: piqod-it-oracle-api-openapi.yml
  format: yaml
  label: PIQOD Oracle API
  slug: piqod-it-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piqod-it/openapi/piqod-it-oracle-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: piqod.it
  spf: true
hosts:
- cert_expires: Feb 16 06:38:03 2027 GMT
  host: piqod.it
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PIQOD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PIQOD, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PIQOD
provider_slug: piqod-it
slug: piqod-it-domain-security
source_filename: piqod-it-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: piqod.it\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 06:38:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: piqod.it\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/piqod-it/security/piqod-it-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Tours
- Ticketing
- Attractions
- Booking
---
