---
api_specs:
- filename: shopgeo-dev-tools-api-openapi.yml
  format: yaml
  label: ShopGEO Tools API
  slug: shopgeo-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopgeo-dev/openapi/shopgeo-dev-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shopgeo.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 19:46:59 2027 GMT
  host: shopgeo.dev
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
name: ShopGEO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShopGEO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ShopGEO
provider_slug: shopgeo-dev
slug: shopgeo-dev-domain-security
source_filename: shopgeo-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shopgeo.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 19:46:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shopgeo.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shopgeo-dev/security/shopgeo-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Generative Engine Optimization
- AI Search Visibility
- E-Commerce
- MCP
- Marketing
- SEO
- x402
---
