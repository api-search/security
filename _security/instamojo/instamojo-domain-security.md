---
api_specs:
- filename: instamojo-authentication-api-openapi.yml
  format: yaml
  label: Instamojo Authentication API
  slug: instamojo-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instamojo/openapi/instamojo-authentication-api-openapi.yml
- filename: instamojo-orders-api-openapi.yml
  format: yaml
  label: Instamojo Orders API
  slug: instamojo-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instamojo/openapi/instamojo-orders-api-openapi.yml
- filename: instamojo-payment-requests-api-openapi.yml
  format: yaml
  label: Instamojo Payment Requests API
  slug: instamojo-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instamojo/openapi/instamojo-payment-requests-api-openapi.yml
- filename: instamojo-payments-api-openapi.yml
  format: yaml
  label: Instamojo Payments API
  slug: instamojo-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instamojo/openapi/instamojo-payments-api-openapi.yml
- filename: instamojo-refunds-api-openapi.yml
  format: yaml
  label: Instamojo Refunds API
  slug: instamojo-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instamojo/openapi/instamojo-refunds-api-openapi.yml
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
  domain: instamojo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
hosts:
- cert_expires: Feb 11 13:43:18 2027 GMT
  host: www.instamojo.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 29 11:28:09 2027 GMT
  host: docs.instamojo.com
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
- cert_expires: Feb 12 20:38:47 2027 GMT
  host: api.instamojo.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Instamojo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Instamojo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Instamojo
provider_slug: instamojo
slug: instamojo-domain-security
source_filename: instamojo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.instamojo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:43:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.instamojo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:28:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.instamojo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:38:47 2027 GMT\n  hsts: null\ndomains:\n- domain: instamojo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instamojo/security/instamojo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- E-Commerce
- India
- Payment Gateway
- Payment Links
- Refunds
- Order
---
