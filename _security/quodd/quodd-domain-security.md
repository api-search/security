---
api_specs:
- filename: quodd-snapshots-api-openapi.yml
  format: yaml
  label: QUODD Snap API
  slug: quodd-snap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quodd/openapi/quodd-snapshots-api-openapi.yml
- filename: quodd-snapshots-api-openapi.yml
  format: yaml
  label: QUODD Batch Snaps API
  slug: quodd-batch-snaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quodd/openapi/quodd-snapshots-api-openapi.yml
- filename: quodd-options-api-openapi.yml
  format: yaml
  label: QUODD Options Snaps API
  slug: quodd-options-snaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quodd/openapi/quodd-options-api-openapi.yml
- filename: quodd-authentication-api-openapi.yml
  format: yaml
  label: QUODD Authentication Token API
  slug: quodd-authentication-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quodd/openapi/quodd-authentication-api-openapi.yml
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
  domain: quodd.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  5 05:29:05 2027 GMT
  host: www.quodd.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 19 11:04:54 2027 GMT
  host: developer.quodd.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: api.quodd.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: QUODD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QUODD, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QUODD
provider_slug: quodd
slug: quodd-domain-security
source_filename: quodd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quodd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 05:29:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.quodd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 11:04:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.quodd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quodd.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quodd/security/quodd-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Market Data
- Real-Time Data
- Financial Data
- Streaming
- Historical Data
- Reference Data
- Quotes
- Fintech
---
