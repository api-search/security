---
api_specs:
- filename: dialu-hu-feed-api-openapi.yml
  format: yaml
  label: Dialu.hu Feed API
  slug: dialu-hu-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-hu/openapi/dialu-hu-feed-api-openapi.yml
- filename: dialu-hu-numbers-api-openapi.yml
  format: yaml
  label: Dialu.hu Numbers API
  slug: dialu-hu-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-hu/openapi/dialu-hu-numbers-api-openapi.yml
- filename: dialu-hu-places-api-openapi.yml
  format: yaml
  label: Dialu.hu Places API
  slug: dialu-hu-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-hu/openapi/dialu-hu-places-api-openapi.yml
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
  domain: dialu.hu
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 14:51:07 2027 GMT
  host: dialu.hu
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
name: Dialu.hu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dialu.hu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dialu.hu
provider_slug: dialu-hu
slug: dialu-hu-domain-security
source_filename: dialu-hu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dialu.hu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 14:51:07 2027 GMT\n  hsts: false\ndomains:\n- domain: dialu.hu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dialu-hu/security/dialu-hu-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Telecommunications
- Hungary
- MCP
- A2A
---
