---
api_specs:
- filename: stamped-customer-actions-api-openapi.yml
  format: yaml
  label: Stamped Customer Actions API
  slug: stamped-customer-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamped/openapi/stamped-customer-actions-api-openapi.yml
- filename: stamped-customers-api-openapi.yml
  format: yaml
  label: Stamped Customers API
  slug: stamped-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamped/openapi/stamped-customers-api-openapi.yml
- filename: stamped-orders-api-openapi.yml
  format: yaml
  label: Stamped Orders API
  slug: stamped-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamped/openapi/stamped-orders-api-openapi.yml
- filename: stamped-products-api-openapi.yml
  format: yaml
  label: Stamped Products API
  slug: stamped-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamped/openapi/stamped-products-api-openapi.yml
- filename: stamped-program-reporting-api-openapi.yml
  format: yaml
  label: Stamped Program Reporting API
  slug: stamped-program-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stamped/openapi/stamped-program-reporting-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stamped.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: stamped.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:14:24 2027 GMT
  host: developers.stamped.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Stamped Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stamped, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Stamped
provider_slug: stamped
slug: stamped-domain-security
source_filename: stamped-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stamped.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: false\n- host: developers.stamped.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:14:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stamped.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stamped/security/stamped-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Reviews
- Ratings
- Loyalty
- E-Commerce
- Customer Marketing
- Shopify
- Loyalty & Incentives
---
