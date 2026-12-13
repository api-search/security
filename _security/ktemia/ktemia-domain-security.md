---
api_specs:
- filename: ktemia-openapi.yml
  format: yaml
  label: Ktemia API
  slug: ktemia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ktemia/openapi/ktemia-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: ktemia.com
  spf: true
hosts:
- cert_expires: Apr  5 11:31:36 2027 GMT
  host: www.ktemia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 20 14:39:08 2027 GMT
  host: api.ktemia.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ktemia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ktemia, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ktemia
provider_slug: ktemia
slug: ktemia-domain-security
source_filename: ktemia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ktemia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 11:31:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ktemia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:39:08 2027 GMT\n  hsts: null\ndomains:\n- domain: ktemia.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ktemia/security/ktemia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Search
- Flights
- Hotels
- Cars
- Real Estate
- Car Rental
- Price Comparison
- MCP
---
