---
api_specs:
- filename: the-waterline-com-openapi.yml
  format: yaml
  label: The Waterline Data API
  slug: data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-waterline-com/openapi/the-waterline-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: the-waterline.com
  spf: true
hosts:
- cert_expires: Feb  2 00:00:51 2027 GMT
  host: the-waterline.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Waterline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Waterline, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Waterline
provider_slug: the-waterline-com
slug: the-waterline-com-domain-security
source_filename: the-waterline-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: the-waterline.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 00:00:51 2027 GMT\n  hsts: false\ndomains:\n- domain: the-waterline.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-waterline-com/security/the-waterline-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Water
- Drought
- Reservoirs
- Open Data
- Environment
- MCP
---
