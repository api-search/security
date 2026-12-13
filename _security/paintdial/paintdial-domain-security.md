---
api_specs:
- filename: paintdial-openapi.yml
  format: yaml
  label: PaintDial MCP Connector
  slug: paintdial-mcp
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paintdial/openapi/paintdial-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: paintdial.co.uk
  spf: true
hosts:
- cert_expires: Jan 30 18:10:11 2027 GMT
  host: www.paintdial.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PaintDial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PaintDial, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PaintDial
provider_slug: paintdial
slug: paintdial-domain-security
source_filename: paintdial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paintdial.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:10:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: paintdial.co.uk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paintdial/security/paintdial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Paint
- Colour Matching
- Home Improvement
- Interior Design
- MCP
- Free APIs
- United Kingdom
- Company
---
