---
api_specs:
- filename: telr-agreements-api-openapi.yml
  format: yaml
  label: Telr Agreements API
  slug: telr-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telr/openapi/telr-agreements-api-openapi.yml
- filename: telr-hosted-payment-page-api-openapi.yml
  format: yaml
  label: Telr Hosted Payment Page API
  slug: telr-hosted-payment-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telr/openapi/telr-hosted-payment-page-api-openapi.yml
- filename: telr-payments-api-api-openapi.yml
  format: yaml
  label: Telr Payments API
  slug: telr-payments-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telr/openapi/telr-payments-api-api-openapi.yml
- filename: telr-remote-api-openapi.yml
  format: yaml
  label: Telr Remote API
  slug: telr-remote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telr/openapi/telr-remote-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: telr.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Mar  1 07:33:22 2027 GMT
  host: telr.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 21:09:48 2027 GMT
  host: docs.telr.com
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
- cert_expires: Mar  1 07:33:22 2027 GMT
  host: secure.telr.com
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
name: Telr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Telr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Telr
provider_slug: telr
slug: telr-domain-security
source_filename: telr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: telr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 07:33:22 2027 GMT\n  hsts: false\n- host: docs.telr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:09:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: secure.telr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 07:33:22 2027 GMT\n  hsts: null\ndomains:\n- domain: telr.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/telr/security/telr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Payment Gateway
- Fintech
- MENA
- United Arab Emirates
---
