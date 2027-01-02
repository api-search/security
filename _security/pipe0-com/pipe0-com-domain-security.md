---
api_specs:
- filename: pipe0-com-openapi-openapi.json
  format: json
  label: Pipe0 API Openapi API
  slug: pipe0-api-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipe0-com/openapi/_original/pipe0-com-openapi-openapi.json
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
  domain: pipe0.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 11:47:37 2027 GMT
  host: pipe0.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 16 09:47:49 2027 GMT
  host: api.pipe0.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: pipe0 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pipe0, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: pipe0
provider_slug: pipe0-com
slug: pipe0-com-domain-security
source_filename: pipe0-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pipe0.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 11:47:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pipe0.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 09:47:49 2027 GMT\n  hsts: false\ndomains:\n- domain: pipe0.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pipe0-com/security/pipe0-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- GTM Automation
- Data Enrichment
- MCP Server
- AI Platform
- Lead Routing
---
