---
api_specs:
- filename: synchronity-app-auth-api-openapi.yml
  format: yaml
  label: Synchronity Auth API
  slug: synchronity-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-auth-api-openapi.yml
- filename: synchronity-app-cart-api-openapi.yml
  format: yaml
  label: Synchronity Cart API
  slug: synchronity-app-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-cart-api-openapi.yml
- filename: synchronity-app-checkout-api-openapi.yml
  format: yaml
  label: Synchronity Checkout API
  slug: synchronity-app-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-checkout-api-openapi.yml
- filename: synchronity-app-discovery-api-openapi.yml
  format: yaml
  label: Synchronity Discovery API
  slug: synchronity-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-discovery-api-openapi.yml
- filename: synchronity-app-multi-site-api-openapi.yml
  format: yaml
  label: Synchronity Multi Site API
  slug: synchronity-app-multi-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-multi-site-api-openapi.yml
- filename: synchronity-app-payments-api-openapi.yml
  format: yaml
  label: Synchronity Payments API
  slug: synchronity-app-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-payments-api-openapi.yml
- filename: synchronity-app-products-api-openapi.yml
  format: yaml
  label: Synchronity Products API
  slug: synchronity-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: synchronity.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 12:42:14 2027 GMT
  host: synchronity.app
  hsts: false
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
- cert_expires: Mar  2 12:42:14 2027 GMT
  host: api.synchronity.app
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Synchronity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synchronity, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Synchronity
provider_slug: synchronity-app
slug: synchronity-app-domain-security
source_filename: synchronity-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: synchronity.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:42:14 2027 GMT\n  hsts: false\n- host: api.synchronity.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:42:14 2027 GMT\n  hsts: null\ndomains:\n- domain: synchronity.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synchronity-app/security/synchronity-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Commerce Infrastructure
- AI Assistant
- Storefront Integration
- Identity Tokens
- Human Delegation
- Unified Gateway
---
