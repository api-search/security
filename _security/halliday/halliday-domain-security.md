---
api_specs:
- filename: halliday-assets-api-openapi.yml
  format: yaml
  label: Halliday Assets API
  slug: halliday-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halliday/openapi/halliday-assets-api-openapi.yml
- filename: halliday-chains-api-openapi.yml
  format: yaml
  label: Halliday Chains API
  slug: halliday-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halliday/openapi/halliday-chains-api-openapi.yml
- filename: halliday-payments-api-openapi.yml
  format: yaml
  label: Halliday Payments API
  slug: halliday-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halliday/openapi/halliday-payments-api-openapi.yml
- filename: halliday-webhooks-api-openapi.yml
  format: yaml
  label: Halliday Webhooks API
  slug: halliday-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halliday/openapi/halliday-webhooks-api-openapi.yml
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
  domain: halliday.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 03:39:45 2027 GMT
  host: www.halliday.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 14:21:19 2027 GMT
  host: docs.halliday.xyz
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
- cert_expires: Jul  2 06:03:42 2027 GMT
  host: v2.prod.halliday.xyz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Halliday Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Halliday, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Halliday
provider_slug: halliday
slug: halliday-domain-security
source_filename: halliday-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.halliday.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:39:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.halliday.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:21:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: v2.prod.halliday.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 06:03:42 2027 GMT\n  hsts: false\ndomains:\n- domain: halliday.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/halliday/security/halliday-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Cryptocurrency
- Blockchain
- Web3
- On-Ramp
- Swap
- DeFi
- Agentic Workflows
- Fintech
---
