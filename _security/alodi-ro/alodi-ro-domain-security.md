---
api_specs:
- filename: alodi-ro-feed-api-openapi.yml
  format: yaml
  label: Alodi.ro Feed API
  slug: alodi-ro-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alodi-ro/openapi/alodi-ro-feed-api-openapi.yml
- filename: alodi-ro-numbers-api-openapi.yml
  format: yaml
  label: Alodi.ro Numbers API
  slug: alodi-ro-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alodi-ro/openapi/alodi-ro-numbers-api-openapi.yml
- filename: alodi-ro-places-api-openapi.yml
  format: yaml
  label: Alodi.ro Places API
  slug: alodi-ro-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alodi-ro/openapi/alodi-ro-places-api-openapi.yml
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
  domain: alodi.ro
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 12:18:09 2027 GMT
  host: alodi.ro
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
name: Alodi.ro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alodi.ro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Alodi.ro
provider_slug: alodi-ro
slug: alodi-ro-domain-security
source_filename: alodi-ro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alodi.ro\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 12:18:09 2027 GMT\n  hsts: false\ndomains:\n- domain: alodi.ro\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alodi-ro/security/alodi-ro-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Phone Number Lookup
- Caller ID
- Spam Calls
- Reviews
- Telecommunications
- Romania
- MCP
- A2A
---
