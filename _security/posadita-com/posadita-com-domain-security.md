---
api_specs:
- filename: posadita-com-public-api-openapi.yml
  format: yaml
  label: Posadita Public API
  slug: posadita-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posadita-com/openapi/posadita-com-public-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: posadita.com
  spf: true
hosts:
- cert_expires: Jan 20 17:16:31 2027 GMT
  host: posadita.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Posadita Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Posadita, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Posadita
provider_slug: posadita-com
slug: posadita-com-domain-security
source_filename: posadita-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: posadita.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 17:16:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: posadita.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/posadita-com/security/posadita-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Rentals
- Property Management
- AI Integration
- Direct Booking
- Channel Manager
---
