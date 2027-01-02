---
api_specs:
- filename: signature-theme-com-a2a-api-openapi.yml
  format: yaml
  label: X420 agent services A2a API
  slug: signature-theme-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signature-theme-com/openapi/signature-theme-com-a2a-api-openapi.yml
- filename: signature-theme-com-sitescan-api-openapi.yml
  format: yaml
  label: X420 agent services Sitescan API
  slug: signature-theme-com-sitescan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signature-theme-com/openapi/signature-theme-com-sitescan-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: signature-theme.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 20:27:24 2027 GMT
  host: signature-theme.com
  hsts: false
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
name: X420 agent services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for X420 agent services, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: X420 agent services
provider_slug: signature-theme-com
slug: signature-theme-com-domain-security
source_filename: signature-theme-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signature-theme.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 20:27:24 2027 GMT\n  hsts: false\ndomains:\n- domain: signature-theme.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signature-theme-com/security/signature-theme-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Agents
- x402
- Payments
- MCP
- A2A
- Blockchain
- Web Audit
- Weather
- Geospatial
---
