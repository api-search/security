---
api_specs:
- filename: product-fruits-events-api-openapi.yml
  format: yaml
  label: Product Fruits Events API
  slug: product-fruits-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/product-fruits/openapi/product-fruits-events-api-openapi.yml
- filename: product-fruits-feedback-api-openapi.yml
  format: yaml
  label: Product Fruits Feedback API
  slug: product-fruits-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/product-fruits/openapi/product-fruits-feedback-api-openapi.yml
- filename: product-fruits-knowledge-base-api-openapi.yml
  format: yaml
  label: Product Fruits Knowledge Base API
  slug: product-fruits-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/product-fruits/openapi/product-fruits-knowledge-base-api-openapi.yml
- filename: product-fruits-users-api-openapi.yml
  format: yaml
  label: Product Fruits Users API
  slug: product-fruits-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/product-fruits/openapi/product-fruits-users-api-openapi.yml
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
  domain: productfruits.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 10 07:25:08 2027 GMT
  host: productfruits.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: help.productfruits.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 24 00:11:44 2027 GMT
  host: api.productfruits.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Product Fruits Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Product Fruits, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Product Fruits
provider_slug: product-fruits
slug: product-fruits-domain-security
source_filename: product-fruits-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: productfruits.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:25:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.productfruits.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.productfruits.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 00:11:44 2027 GMT\n  hsts: null\ndomains:\n- domain: productfruits.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/product-fruits/security/product-fruits-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Product Adoption
- User Onboarding
- In-App Guidance
- Checklists
- NPS Surveys
- Announcements
- User Segmentation
- Software-as-a-Service
---
