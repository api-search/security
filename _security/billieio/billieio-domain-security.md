---
api_specs:
- filename: billieio-authentication-api-openapi.yml
  format: yaml
  label: Billieio Authentication API
  slug: billieio-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billieio/openapi/billieio-authentication-api-openapi.yml
- filename: billieio-back-end-order-creation-api-openapi.yml
  format: yaml
  label: Billieio Back-end Order Creation API
  slug: billieio-back-end-order-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billieio/openapi/billieio-back-end-order-creation-api-openapi.yml
- filename: billieio-captures-api-openapi.yml
  format: yaml
  label: Billieio Captures API
  slug: billieio-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billieio/openapi/billieio-captures-api-openapi.yml
- filename: billieio-front-end-order-creation-api-openapi.yml
  format: yaml
  label: Billieio Front-end Order Creation API
  slug: billieio-front-end-order-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billieio/openapi/billieio-front-end-order-creation-api-openapi.yml
- filename: billieio-order-management-api-openapi.yml
  format: yaml
  label: Billieio Order Management API
  slug: billieio-order-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billieio/openapi/billieio-order-management-api-openapi.yml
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
- cert_expires: Feb 20 23:49:49 2027 GMT
  host: paella-sandbox.billie.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Billieio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Billieio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Billieio
provider_slug: billieio
slug: billieio-domain-security
source_filename: billieio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.billie.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.billie.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:55:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: paella-sandbox.billie.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:49:49 2027 GMT\n  hsts: null\ndomains:\n- domain: billie.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/billieio/security/billieio-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Fintech
- Payments
- B2B
- Europe
---
