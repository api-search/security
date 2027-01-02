---
api_specs:
- filename: shveik-discovery-api-openapi.yml
  format: yaml
  label: shveik Discovery API
  slug: shveik-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shveik/openapi/shveik-discovery-api-openapi.yml
- filename: shveik-scraping-api-openapi.yml
  format: yaml
  label: shveik Scraping API
  slug: shveik-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shveik/openapi/shveik-scraping-api-openapi.yml
- filename: shveik-browser-api-openapi.yml
  format: yaml
  label: Shveik Browser API
  slug: shveik-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shveik/openapi/shveik-browser-api-openapi.yml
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
  domain: shveik.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 23:44:07 2027 GMT
  host: shveik.dev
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
- cert_expires: Jan 18 23:44:07 2027 GMT
  host: agdata.shveik.dev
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
- host: agmail.shveik.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shveik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shveik, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shveik
provider_slug: shveik
slug: shveik-domain-security
source_filename: shveik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shveik.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:44:07 2027 GMT\n  hsts: false\n- host: agdata.shveik.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:44:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: agmail.shveik.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: shveik.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/shveik/security/shveik-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- x402
- Web Scraping
- Proxies
- Email
- VPS
- Escrow
- MCP
- Stablecoins
---
