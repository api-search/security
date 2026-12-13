---
api_specs:
- filename: mydriverparis-com-openapi.yml
  format: yaml
  label: MyDriverParis Booking API
  slug: mydriverparis-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydriverparis-com/openapi/mydriverparis-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-11'
    index:
    - alpn:
      - mcp
      - h2
      target: mcp-mydriverparis.mydriverparis.workers.dev
    published: true
  dnssec: true
  domain: mydriverparis.com
  spf: true
hosts:
- cert_expires: Mar  1 11:46:09 2027 GMT
  host: www.mydriverparis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MyDriverParis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyDriverParis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: MyDriverParis
provider_slug: mydriverparis-com
slug: mydriverparis-com-domain-security
source_filename: mydriverparis-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mydriverparis.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 11:46:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mydriverparis.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: true\n    index:\n    - target: mcp-mydriverparis.mydriverparis.workers.dev\n      alpn:\n      - mcp\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/mydriverparis-com/security/mydriverparis-com-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC
tags:
- Company
- Transportation
- Chauffeur
- Travel
- MCP
- Booking
- Paris
---
