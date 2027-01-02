---
api_specs:
- filename: bnm-farm-free-api-openapi.yml
  format: yaml
  label: BNM Data Shop Free API
  slug: bnm-farm-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bnm-farm/openapi/bnm-farm-free-api-openapi.yml
- filename: bnm-farm-paid-api-openapi.yml
  format: yaml
  label: BNM Data Shop Paid API
  slug: bnm-farm-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bnm-farm/openapi/bnm-farm-paid-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bnm.farm
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 21:35:32 2027 GMT
  host: bnm.farm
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
- cert_expires: Feb 14 21:35:32 2027 GMT
  host: ticks.bnm.farm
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BNM Data Shop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BNM Data Shop, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: BNM Data Shop
provider_slug: bnm-farm
slug: bnm-farm-domain-security
source_filename: bnm-farm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bnm.farm\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:35:32 2027 GMT\n  hsts: false\n- host: ticks.bnm.farm\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:35:32 2027 GMT\n  hsts: false\ndomains:\n- domain: bnm.farm\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bnm-farm/security/bnm-farm-domain-security.yml
summary_line: TLSv1.3
tags:
- Data
- Marketplace
- Compliance
- Agents
---
