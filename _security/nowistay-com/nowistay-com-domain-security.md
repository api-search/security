---
api_specs:
- filename: nowistay-com-public-openapi.json
  format: json
  label: Nowistay Public API
  slug: nowistay-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowistay-com/openapi/_original/nowistay-com-public-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: nowistay.com
  spf: true
hosts:
- cert_expires: Jan 13 09:16:21 2027 GMT
  host: www.nowistay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: api.nowistay.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nowistay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nowistay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nowistay
provider_slug: nowistay-com
slug: nowistay-com-domain-security
source_filename: nowistay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nowistay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 09:16:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nowistay.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nowistay.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nowistay-com/security/nowistay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vacation Rental Software
- Channel Manager
- AI Guest Messaging
- Direct Booking
- Dynamic Pricing
- Smart Locks
---
