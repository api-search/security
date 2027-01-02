---
api_specs:
- filename: dialu-pl-feed-api-openapi.yml
  format: yaml
  label: Dialu.pl Feed API
  slug: dialu-pl-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-pl/openapi/dialu-pl-feed-api-openapi.yml
- filename: dialu-pl-numbers-api-openapi.yml
  format: yaml
  label: Dialu.pl Numbers API
  slug: dialu-pl-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-pl/openapi/dialu-pl-numbers-api-openapi.yml
- filename: dialu-pl-places-api-openapi.yml
  format: yaml
  label: Dialu.pl Places API
  slug: dialu-pl-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialu-pl/openapi/dialu-pl-places-api-openapi.yml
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
  domain: dialu.pl
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 12:32:22 2027 GMT
  host: dialu.pl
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
name: Dialu.pl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dialu.pl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dialu.pl
provider_slug: dialu-pl
slug: dialu-pl-domain-security
source_filename: dialu-pl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dialu.pl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 12:32:22 2027 GMT\n  hsts: false\ndomains:\n- domain: dialu.pl\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dialu-pl/security/dialu-pl-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Telecommunications
- Poland
- MCP
- A2A
---
