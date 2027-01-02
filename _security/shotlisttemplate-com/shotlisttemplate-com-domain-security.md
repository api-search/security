---
api_specs:
- filename: shotlisttemplate-com-calculate-api-openapi.yml
  format: yaml
  label: Shot List Template Calculate API
  slug: shotlisttemplate-com-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlisttemplate-com/openapi/shotlisttemplate-com-calculate-api-openapi.yml
- filename: shotlisttemplate-com-mcp-api-openapi.yml
  format: yaml
  label: Shot List Template MCP API
  slug: shotlisttemplate-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlisttemplate-com/openapi/shotlisttemplate-com-mcp-api-openapi.yml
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
  domain: shotlisttemplate.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 03:35:12 2027 GMT
  host: shotlisttemplate.com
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
name: Shot List Template Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shot List Template, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Shot List Template
provider_slug: shotlisttemplate-com
slug: shotlisttemplate-com-domain-security
source_filename: shotlisttemplate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shotlisttemplate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:35:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shotlisttemplate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shotlisttemplate-com/security/shotlisttemplate-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Film Production
- Shot List
- Templates
- Video Production
---
