---
api_specs:
- filename: arcjet-decide-api-openapi.yml
  format: yaml
  label: Arcjet Decide API
  slug: arcjet-decide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcjet/openapi/arcjet-decide-api-openapi.yml
- filename: arcjet-report-api-openapi.yml
  format: yaml
  label: Arcjet Report API
  slug: arcjet-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcjet/openapi/arcjet-report-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: arcjet.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Jan 18 22:38:41 2027 GMT
  host: arcjet.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 10:47:48 2027 GMT
  host: docs.arcjet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:59:56 2027 GMT
  host: decide.arcjet.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arcjet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arcjet, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Arcjet
provider_slug: arcjet
slug: arcjet-domain-security
source_filename: arcjet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arcjet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 22:38:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.arcjet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 10:47:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: decide.arcjet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:56 2027 GMT\n  hsts: null\ndomains:\n- domain: arcjet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arcjet/security/arcjet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Rate Limiting
- Bot Detection
- WAF
- Developer Security
---
