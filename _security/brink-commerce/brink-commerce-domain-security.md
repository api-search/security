---
api_specs:
- filename: brink-commerce-custom-api-openapi.yml
  format: yaml
  label: Brink Commerce Custom API
  slug: brink-commerce-custom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brink-commerce/openapi/brink-commerce-custom-api-openapi.yml
- filename: brink-commerce-deliveries-api-openapi.yml
  format: yaml
  label: Brink Commerce Deliveries API
  slug: brink-commerce-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brink-commerce/openapi/brink-commerce-deliveries-api-openapi.yml
- filename: brink-commerce-orders-api-openapi.yml
  format: yaml
  label: Brink Commerce Orders API
  slug: brink-commerce-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brink-commerce/openapi/brink-commerce-orders-api-openapi.yml
- filename: brink-commerce-products-api-openapi.yml
  format: yaml
  label: Brink Commerce Products API
  slug: brink-commerce-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brink-commerce/openapi/brink-commerce-products-api-openapi.yml
- filename: brink-commerce-technical-api-openapi.yml
  format: yaml
  label: Brink Commerce Technical API
  slug: brink-commerce-technical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brink-commerce/openapi/brink-commerce-technical-api-openapi.yml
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
  domain: brinkcommerce.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  7 17:29:07 2027 GMT
  host: www.brinkcommerce.com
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
- cert_expires: Feb  7 04:51:56 2027 GMT
  host: docs.brinkcommerce.com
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
name: Brink Commerce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brink Commerce, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Brink Commerce
provider_slug: brink-commerce
slug: brink-commerce-domain-security
source_filename: brink-commerce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brinkcommerce.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 17:29:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.brinkcommerce.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 04:51:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: brinkcommerce.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/brink-commerce/security/brink-commerce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Platform
- Enterprise
- Composable
---
