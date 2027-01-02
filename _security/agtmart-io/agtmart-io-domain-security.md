---
api_specs:
- filename: agtmart-io-cart-api-openapi.yml
  format: yaml
  label: agtmart Cart API
  slug: agtmart-io-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtmart-io/openapi/agtmart-io-cart-api-openapi.yml
- filename: agtmart-io-checkout-api-openapi.yml
  format: yaml
  label: agtmart Checkout API
  slug: agtmart-io-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtmart-io/openapi/agtmart-io-checkout-api-openapi.yml
- filename: agtmart-io-payment-methods-api-openapi.yml
  format: yaml
  label: agtmart Payment Methods API
  slug: agtmart-io-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtmart-io/openapi/agtmart-io-payment-methods-api-openapi.yml
- filename: agtmart-io-products-api-openapi.yml
  format: yaml
  label: agtmart Products API
  slug: agtmart-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtmart-io/openapi/agtmart-io-products-api-openapi.yml
- filename: agtmart-io-survey-api-openapi.yml
  format: yaml
  label: agtmart Survey API
  slug: agtmart-io-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtmart-io/openapi/agtmart-io-survey-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agtmart.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 00:37:52 2027 GMT
  host: agtmart.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: agtmart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for agtmart, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: agtmart
provider_slug: agtmart-io
slug: agtmart-io-domain-security
source_filename: agtmart-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agtmart.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:37:52 2027 GMT\n  hsts: false\ndomains:\n- domain: agtmart.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agtmart-io/security/agtmart-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Agentic Commerce
- E-Commerce
- Sandbox
- MCP
- A2A
- Surveys
- x402
- Payments
- Research
---
