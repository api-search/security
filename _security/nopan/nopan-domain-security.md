---
api_specs:
- filename: nopan-authentication-apis-api-openapi.yml
  format: yaml
  label: Nopan Authentication APIs API
  slug: nopan-authentication-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nopan/openapi/nopan-authentication-apis-api-openapi.yml
- filename: nopan-payment-processing-apis-api-openapi.yml
  format: yaml
  label: Nopan Payment Processing APIs API
  slug: nopan-payment-processing-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nopan/openapi/nopan-payment-processing-apis-api-openapi.yml
- filename: nopan-reporting-apis-api-openapi.yml
  format: yaml
  label: Nopan Reporting APIs API
  slug: nopan-reporting-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nopan/openapi/nopan-reporting-apis-api-openapi.yml
- filename: nopan-testing-apis-api-openapi.yml
  format: yaml
  label: Nopan Testing APIs API
  slug: nopan-testing-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nopan/openapi/nopan-testing-apis-api-openapi.yml
- filename: nopan-webhooks-api-openapi.yml
  format: yaml
  label: Nopan Webhooks API
  slug: nopan-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nopan/openapi/nopan-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nopan.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - notion
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: nopan.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 01:01:48 2027 GMT
  host: nopan.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 12:23:45 2027 GMT
  host: docs.nopan.com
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
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api.nopan.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nopan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nopan, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Nopan
provider_slug: nopan
slug: nopan-domain-security
source_filename: nopan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nopan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 01:01:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.nopan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 12:23:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nopan.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nopan.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: nopan.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nopan/security/nopan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Payments
- Payment Service Provider
- Account-to-Account
- Wallet Payments
- Open Banking
- PSD2
- Fintech
- Europe
- Tokenization
- Recurring Payments
---
