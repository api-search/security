---
api_specs:
- filename: dialo-be-feed-api-openapi.yml
  format: yaml
  label: Dialo.be Feed API
  slug: dialo-be-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-be/openapi/dialo-be-feed-api-openapi.yml
- filename: dialo-be-numbers-api-openapi.yml
  format: yaml
  label: Dialo.be Numbers API
  slug: dialo-be-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-be/openapi/dialo-be-numbers-api-openapi.yml
- filename: dialo-be-places-api-openapi.yml
  format: yaml
  label: Dialo.be Places API
  slug: dialo-be-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-be/openapi/dialo-be-places-api-openapi.yml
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
  domain: dialo.be
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 13:15:22 2027 GMT
  host: dialo.be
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
name: Dialo.be Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dialo.be, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dialo.be
provider_slug: dialo-be
slug: dialo-be-domain-security
source_filename: dialo-be-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dialo.be\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 13:15:22 2027 GMT\n  hsts: false\ndomains:\n- domain: dialo.be\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dialo-be/security/dialo-be-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Telecommunications
- Belgium
- MCP
- A2A
- Open Data
---
