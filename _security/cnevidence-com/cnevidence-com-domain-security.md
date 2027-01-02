---
api_specs:
- filename: cnevidence-com-free-api-openapi.yml
  format: yaml
  label: CN Evidence Free API
  slug: cnevidence-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnevidence-com/openapi/cnevidence-com-free-api-openapi.yml
- filename: cnevidence-com-x402-api-openapi.yml
  format: yaml
  label: CN Evidence X402 API
  slug: cnevidence-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnevidence-com/openapi/cnevidence-com-x402-api-openapi.yml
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
  domain: cnevidence.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 19:00:23 2027 GMT
  host: cnevidence.com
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
- cert_expires: Feb  7 20:05:37 2027 GMT
  host: mcp.cnevidence.com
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
- cert_expires: Feb  7 20:07:01 2027 GMT
  host: api.cnevidence.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CN Evidence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CN Evidence, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CN Evidence
provider_slug: cnevidence-com
slug: cnevidence-com-domain-security
source_filename: cnevidence-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cnevidence.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:00:23 2027 GMT\n  hsts: false\n- host: mcp.cnevidence.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:05:37 2027 GMT\n  hsts: false\n- host: api.cnevidence.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:07:01 2027 GMT\n  hsts: false\ndomains:\n- domain: cnevidence.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cnevidence-com/security/cnevidence-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- China
- Company Data
- Due Diligence
- Supplier Screening
- KYB
- x402
- Payments
- MCP
- Business Information
---
