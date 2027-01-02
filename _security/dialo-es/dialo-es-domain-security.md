---
api_specs:
- filename: dialo-es-feed-api-openapi.yml
  format: yaml
  label: Dialo.es Feed API
  slug: dialo-es-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-es/openapi/dialo-es-feed-api-openapi.yml
- filename: dialo-es-numbers-api-openapi.yml
  format: yaml
  label: Dialo.es Numbers API
  slug: dialo-es-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-es/openapi/dialo-es-numbers-api-openapi.yml
- filename: dialo-es-places-api-openapi.yml
  format: yaml
  label: Dialo.es Places API
  slug: dialo-es-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-es/openapi/dialo-es-places-api-openapi.yml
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
  domain: dialo.es
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 10:19:25 2027 GMT
  host: dialo.es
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
name: Dialo.es Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dialo.es, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dialo.es
provider_slug: dialo-es
slug: dialo-es-domain-security
source_filename: dialo-es-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dialo.es\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 10:19:25 2027 GMT\n  hsts: false\ndomains:\n- domain: dialo.es\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dialo-es/security/dialo-es-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Calls
- Reviews
- Telecommunications
- Spain
- MCP
- A2A
---
