---
api_specs:
- filename: dialo-lt-feed-api-openapi.yml
  format: yaml
  label: Dialo.lt Feed API
  slug: dialo-lt-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lt/openapi/dialo-lt-feed-api-openapi.yml
- filename: dialo-lt-numbers-api-openapi.yml
  format: yaml
  label: Dialo.lt Numbers API
  slug: dialo-lt-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lt/openapi/dialo-lt-numbers-api-openapi.yml
- filename: dialo-lt-places-api-openapi.yml
  format: yaml
  label: Dialo.lt Places API
  slug: dialo-lt-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lt/openapi/dialo-lt-places-api-openapi.yml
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
  domain: dialo.lt
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 15:13:49 2027 GMT
  host: dialo.lt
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
name: Dialo.lt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dialo.lt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dialo.lt
provider_slug: dialo-lt
slug: dialo-lt-domain-security
source_filename: dialo-lt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dialo.lt\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 15:13:49 2027 GMT\n  hsts: false\ndomains:\n- domain: dialo.lt\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dialo-lt/security/dialo-lt-domain-security.yml
summary_line: TLSv1.3
tags:
- Caller ID
- Phone Numbers
- Reverse Phone Lookup
- Spam Calls
- Lithuania
- Telecommunications
- MCP
- A2A
- Open Data
---
