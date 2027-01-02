---
api_specs:
- filename: caspar-manufaktur-de-caspar-manufaktur-api-materialien-nlweb-und-projekt-bergaben-api-openapi.yml
  format: yaml
  label: Caspar Manufaktur Caspar Manufaktur API – Materialien, NLWeb Und Projektübergaben API
  slug: caspar-manufaktur-de-caspar-manufaktur-api-materialien-nlweb-und-projekt-bergaben-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspar-manufaktur-de/openapi/caspar-manufaktur-de-caspar-manufaktur-api-materialien-nlweb-und-projekt-bergaben-api-openapi.yml
- filename: caspar-manufaktur-de-health-api-openapi.yml
  format: yaml
  label: Caspar Manufaktur Health API
  slug: caspar-manufaktur-de-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspar-manufaktur-de/openapi/caspar-manufaktur-de-health-api-openapi.yml
- filename: caspar-manufaktur-de-mcp-api-openapi.yml
  format: yaml
  label: Caspar Manufaktur MCP API
  slug: caspar-manufaktur-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspar-manufaktur-de/openapi/caspar-manufaktur-de-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: caspar-manufaktur.de
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 05:43:57 2027 GMT
  host: www.caspar-manufaktur.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Caspar Manufaktur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Caspar Manufaktur, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Caspar Manufaktur
provider_slug: caspar-manufaktur-de
slug: caspar-manufaktur-de-domain-security
source_filename: caspar-manufaktur-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.caspar-manufaktur.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 05:43:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: caspar-manufaktur.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caspar-manufaktur-de/security/caspar-manufaktur-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Manufacturing
- Wallpaper
- Digital Printing
- Interior Design
- B2B
- White Label
- Germany
- MCP
- AI Agents
---
