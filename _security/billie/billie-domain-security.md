---
api_specs:
- filename: billie-authentication-api-openapi.yml
  format: yaml
  label: Billie Authentication API
  slug: billie-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billie/openapi/billie-authentication-api-openapi.yml
- filename: billie-back-end-order-creation-api-openapi.yml
  format: yaml
  label: Billie Back-end Order Creation API
  slug: billie-back-end-order-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billie/openapi/billie-back-end-order-creation-api-openapi.yml
- filename: billie-captures-api-openapi.yml
  format: yaml
  label: Billie Captures API
  slug: billie-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billie/openapi/billie-captures-api-openapi.yml
- filename: billie-front-end-order-creation-api-openapi.yml
  format: yaml
  label: Billie Front-end Order Creation API
  slug: billie-front-end-order-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billie/openapi/billie-front-end-order-creation-api-openapi.yml
- filename: billie-order-management-api-openapi.yml
  format: yaml
  label: Billie Order Management API
  slug: billie-order-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billie/openapi/billie-order-management-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: billie.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: www.billie.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  9 11:55:04 2027 GMT
  host: docs.billie.io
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
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: paella.billie.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Billie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Billie, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Billie
provider_slug: billie
slug: billie-domain-security
source_filename: billie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.billie.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.billie.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:55:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: paella.billie.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: billie.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/billie/security/billie-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Buy Now Pay Later
- B2B
- Invoicing
- Checkout
- Germany
---
