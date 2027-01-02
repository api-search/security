---
api_specs:
- filename: shopper-approved-orders-api-openapi.yml
  format: yaml
  label: Shopper Approved Orders API
  slug: shopper-approved-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopper-approved/openapi/shopper-approved-orders-api-openapi.yml
- filename: shopper-approved-product-reviews-api-openapi.yml
  format: yaml
  label: Shopper Approved Product Reviews API
  slug: shopper-approved-product-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopper-approved/openapi/shopper-approved-product-reviews-api-openapi.yml
- filename: shopper-approved-reviews-api-openapi.yml
  format: yaml
  label: Shopper Approved Reviews API
  slug: shopper-approved-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopper-approved/openapi/shopper-approved-reviews-api-openapi.yml
- filename: shopper-approved-statistics-api-openapi.yml
  format: yaml
  label: Shopper Approved Statistics API
  slug: shopper-approved-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopper-approved/openapi/shopper-approved-statistics-api-openapi.yml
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
  domain: shopperapproved.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 25 16:19:20 2027 GMT
  host: shopperapproved.com
  hsts: false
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
- cert_expires: Feb  4 00:05:53 2027 GMT
  host: help.shopperapproved.com
  hsts: false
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
- cert_expires: Feb  4 00:05:53 2027 GMT
  host: api.shopperapproved.com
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
name: Shopper Approved Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shopper Approved, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Shopper Approved
provider_slug: shopper-approved
slug: shopper-approved-domain-security
source_filename: shopper-approved-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shopperapproved.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:19:20 2027 GMT\n  hsts: false\n- host: help.shopperapproved.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:05:53 2027 GMT\n  hsts: false\n- host: api.shopperapproved.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:05:53 2027 GMT\n  hsts: null\ndomains:\n- domain: shopperapproved.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shopper-approved/security/shopper-approved-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Reviews
- Ratings
- E-Commerce
- Customer Feedback
- Social Proof
---
