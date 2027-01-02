---
api_specs:
- filename: teelaunch-account-api-openapi.yml
  format: yaml
  label: Teelaunch Account API
  slug: teelaunch-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-account-api-openapi.yml
- filename: teelaunch-account-payment-api-openapi.yml
  format: yaml
  label: Teelaunch Account Payment API
  slug: teelaunch-account-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-account-payment-api-openapi.yml
- filename: teelaunch-account-settings-api-openapi.yml
  format: yaml
  label: Teelaunch Account Settings API
  slug: teelaunch-account-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-account-settings-api-openapi.yml
- filename: teelaunch-blank-api-openapi.yml
  format: yaml
  label: Teelaunch Blank API
  slug: teelaunch-blank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-blank-api-openapi.yml
- filename: teelaunch-blank-category-api-openapi.yml
  format: yaml
  label: Teelaunch Blank Category API
  slug: teelaunch-blank-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-blank-category-api-openapi.yml
- filename: teelaunch-orders-api-openapi.yml
  format: yaml
  label: Teelaunch Orders API
  slug: teelaunch-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-orders-api-openapi.yml
- filename: teelaunch-platform-store-product-variants-api-openapi.yml
  format: yaml
  label: Teelaunch Platform Store Product Variants API
  slug: teelaunch-platform-store-product-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-platform-store-product-variants-api-openapi.yml
- filename: teelaunch-platform-store-products-api-openapi.yml
  format: yaml
  label: Teelaunch Platform Store Products API
  slug: teelaunch-platform-store-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-platform-store-products-api-openapi.yml
- filename: teelaunch-platform-stores-api-openapi.yml
  format: yaml
  label: Teelaunch Platform Stores API
  slug: teelaunch-platform-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-platform-stores-api-openapi.yml
- filename: teelaunch-platforms-api-openapi.yml
  format: yaml
  label: Teelaunch Platforms API
  slug: teelaunch-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-platforms-api-openapi.yml
- filename: teelaunch-products-api-openapi.yml
  format: yaml
  label: Teelaunch Products API
  slug: teelaunch-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teelaunch/openapi/teelaunch-products-api-openapi.yml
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
  domain: teelaunch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 01:08:32 2027 GMT
  host: teelaunch.com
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
- cert_expires: Feb 14 01:08:32 2027 GMT
  host: api.teelaunch.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Teelaunch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teelaunch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Teelaunch
provider_slug: teelaunch
slug: teelaunch-domain-security
source_filename: teelaunch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teelaunch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 01:08:32 2027 GMT\n  hsts: false\n- host: api.teelaunch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 01:08:32 2027 GMT\n  hsts: false\ndomains:\n- domain: teelaunch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teelaunch/security/teelaunch-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Print on Demand
- E-Commerce
- Fulfillment
- Dropshipping
- Order
- Shipping
---
