---
api_specs:
- filename: highline-fi-auth-api-openapi.yml
  format: yaml
  label: Highline Auth API
  slug: highline-fi-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highline-fi/openapi/highline-fi-auth-api-openapi.yml
- filename: highline-fi-companies-api-openapi.yml
  format: yaml
  label: Highline Companies API
  slug: highline-fi-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highline-fi/openapi/highline-fi-companies-api-openapi.yml
- filename: highline-fi-connections-api-openapi.yml
  format: yaml
  label: Highline Connections API
  slug: highline-fi-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highline-fi/openapi/highline-fi-connections-api-openapi.yml
- filename: highline-fi-employments-api-openapi.yml
  format: yaml
  label: Highline Employments API
  slug: highline-fi-employments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highline-fi/openapi/highline-fi-employments-api-openapi.yml
- filename: highline-fi-payment-requests-api-openapi.yml
  format: yaml
  label: Highline Payment Requests API
  slug: highline-fi-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highline-fi/openapi/highline-fi-payment-requests-api-openapi.yml
- filename: highline-fi-payments-api-openapi.yml
  format: yaml
  label: Highline Payments API
  slug: highline-fi-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highline-fi/openapi/highline-fi-payments-api-openapi.yml
- filename: highline-fi-products-api-openapi.yml
  format: yaml
  label: Highline Products API
  slug: highline-fi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highline-fi/openapi/highline-fi-products-api-openapi.yml
- filename: highline-fi-settlements-api-openapi.yml
  format: yaml
  label: Highline Settlements API
  slug: highline-fi-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highline-fi/openapi/highline-fi-settlements-api-openapi.yml
- filename: highline-fi-users-api-openapi.yml
  format: yaml
  label: Highline Users API
  slug: highline-fi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/highline-fi/openapi/highline-fi-users-api-openapi.yml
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
  domain: highline.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 15:17:31 2027 GMT
  host: highline.co
  hsts: null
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
- cert_expires: Feb 10 07:58:35 2027 GMT
  host: docs.highline.co
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 20 15:17:31 2027 GMT
  host: api.highline.co
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Highline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Highline, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Highline
provider_slug: highline-fi
slug: highline-fi-domain-security
source_filename: highline-fi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: highline.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:17:31 2027 GMT\n  hsts: null\n- host: docs.highline.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:58:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.highline.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:17:31 2027 GMT\n  hsts: null\ndomains:\n- domain: highline.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/highline-fi/security/highline-fi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Embedded Finance
- Payroll
- Payments
- ACH
- Bill Pay
- Lending
- Direct Deposit
- API-First
- Webhook
- Pay by Paycheck
---
