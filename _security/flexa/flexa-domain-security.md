---
api_specs:
- filename: flexa-assets-api-openapi.yml
  format: yaml
  label: Flexa Assets API
  slug: flexa-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexa/openapi/flexa-assets-api-openapi.yml
- filename: flexa-commerce-intents-api-openapi.yml
  format: yaml
  label: Flexa Commerce Intents API
  slug: flexa-commerce-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexa/openapi/flexa-commerce-intents-api-openapi.yml
- filename: flexa-events-api-openapi.yml
  format: yaml
  label: Flexa Events API
  slug: flexa-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexa/openapi/flexa-events-api-openapi.yml
- filename: flexa-refunds-api-openapi.yml
  format: yaml
  label: Flexa Refunds API
  slug: flexa-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexa/openapi/flexa-refunds-api-openapi.yml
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
  domain: flexa.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 08:57:42 2027 GMT
  host: flexa.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 10:31:56 2027 GMT
  host: docs.flexa.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 10 14:30:52 2027 GMT
  host: api.flexa.co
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
name: Flexa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flexa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Flexa
provider_slug: flexa
slug: flexa-domain-security
source_filename: flexa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flexa.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 08:57:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.flexa.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:31:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.flexa.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 14:30:52 2027 GMT\n  hsts: null\ndomains:\n- domain: flexa.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n\
  \  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flexa/security/flexa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Payments
- Digital Currency
- Fintech
- Blockchain
- Merchant Payments
- Web3
---
