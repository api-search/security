---
api_specs:
- filename: the-scramble-com-openapi.yml
  format: yaml
  label: The Scramble Data API
  slug: the-scramble-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-scramble-com/openapi/the-scramble-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: the-scramble.com
  spf: true
hosts:
- cert_expires: Feb  3 00:11:33 2027 GMT
  host: the-scramble.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Scramble Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Scramble, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Scramble
provider_slug: the-scramble-com
slug: the-scramble-com-domain-security
source_filename: the-scramble-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: the-scramble.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 00:11:33 2027 GMT\n  hsts: false\ndomains:\n- domain: the-scramble.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-scramble-com/security/the-scramble-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agriculture
- Eggs
- Commodity Prices
- Market Data
- Open Data
- MCP
---
