---
api_specs:
- filename: dialo-cz-feed-api-openapi.yml
  format: yaml
  label: Dialo.cz Feed API
  slug: dialo-cz-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-cz/openapi/dialo-cz-feed-api-openapi.yml
- filename: dialo-cz-numbers-api-openapi.yml
  format: yaml
  label: Dialo.cz Numbers API
  slug: dialo-cz-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-cz/openapi/dialo-cz-numbers-api-openapi.yml
- filename: dialo-cz-places-api-openapi.yml
  format: yaml
  label: Dialo.cz Places API
  slug: dialo-cz-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-cz/openapi/dialo-cz-places-api-openapi.yml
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
  domain: dialo.cz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 17:56:52 2027 GMT
  host: dialo.cz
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
name: Dialo.cz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dialo.cz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dialo.cz
provider_slug: dialo-cz
slug: dialo-cz-domain-security
source_filename: dialo-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dialo.cz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:56:52 2027 GMT\n  hsts: false\ndomains:\n- domain: dialo.cz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dialo-cz/security/dialo-cz-domain-security.yml
summary_line: TLSv1.3
tags:
- Caller ID
- Phone Number Lookup
- Spam Detection
- Reviews
- Telecommunications
- Czech Republic
- MCP
- A2A
- Open Data
---
