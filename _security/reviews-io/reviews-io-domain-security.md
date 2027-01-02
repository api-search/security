---
api_specs:
- filename: reviews-io-company-reviews-api-openapi.yml
  format: yaml
  label: REVIEWS.io Company Reviews API
  slug: reviews-io-company-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviews-io/openapi/reviews-io-company-reviews-api-openapi.yml
- filename: reviews-io-invitations-api-openapi.yml
  format: yaml
  label: REVIEWS.io Invitations API
  slug: reviews-io-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviews-io/openapi/reviews-io-invitations-api-openapi.yml
- filename: reviews-io-product-reviews-api-openapi.yml
  format: yaml
  label: REVIEWS.io Product Reviews API
  slug: reviews-io-product-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviews-io/openapi/reviews-io-product-reviews-api-openapi.yml
- filename: reviews-io-questions-api-openapi.yml
  format: yaml
  label: REVIEWS.io Questions API
  slug: reviews-io-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviews-io/openapi/reviews-io-questions-api-openapi.yml
- filename: reviews-io-ratings-api-openapi.yml
  format: yaml
  label: REVIEWS.io Ratings API
  slug: reviews-io-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviews-io/openapi/reviews-io-ratings-api-openapi.yml
- filename: reviews-io-webhooks-api-openapi.yml
  format: yaml
  label: REVIEWS.io Webhooks API
  slug: reviews-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviews-io/openapi/reviews-io-webhooks-api-openapi.yml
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
  domain: reviews.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
  - hubspot
  - openai
  - stripe
hosts:
- cert_expires: Jan 27 07:22:46 2027 GMT
  host: www.reviews.io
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
- cert_expires: Feb 11 21:57:54 2027 GMT
  host: developer.reviews.io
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
- cert_expires: Jan 27 07:22:46 2027 GMT
  host: api.reviews.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: REVIEWS.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for REVIEWS.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: REVIEWS.io
provider_slug: reviews-io
slug: reviews-io-domain-security
source_filename: reviews-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reviews.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:22:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.reviews.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:57:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.reviews.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:22:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: reviews.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - amazon-ses\n  - google\n  - hubspot\n  - openai\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reviews-io/security/reviews-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Reviews
- UGC
- Ratings
- Reputation
- E-Commerce
---
