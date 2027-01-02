---
api_specs:
- filename: opencart-affiliates-api-openapi.yml
  format: yaml
  label: OpenCart Affiliates API
  slug: opencart-affiliates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencart/openapi/opencart-affiliates-api-openapi.yml
- filename: opencart-authentication-api-openapi.yml
  format: yaml
  label: OpenCart Authentication API
  slug: opencart-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencart/openapi/opencart-authentication-api-openapi.yml
- filename: opencart-cart-api-openapi.yml
  format: yaml
  label: OpenCart Cart API
  slug: opencart-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencart/openapi/opencart-cart-api-openapi.yml
- filename: opencart-customer-api-openapi.yml
  format: yaml
  label: OpenCart Customer API
  slug: opencart-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencart/openapi/opencart-customer-api-openapi.yml
- filename: opencart-orders-api-openapi.yml
  format: yaml
  label: OpenCart Orders API
  slug: opencart-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencart/openapi/opencart-orders-api-openapi.yml
- filename: opencart-payment-address-api-openapi.yml
  format: yaml
  label: OpenCart Payment Address API
  slug: opencart-payment-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencart/openapi/opencart-payment-address-api-openapi.yml
- filename: opencart-payment-methods-api-openapi.yml
  format: yaml
  label: OpenCart Payment Methods API
  slug: opencart-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencart/openapi/opencart-payment-methods-api-openapi.yml
- filename: opencart-shipping-address-api-openapi.yml
  format: yaml
  label: OpenCart Shipping Address API
  slug: opencart-shipping-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencart/openapi/opencart-shipping-address-api-openapi.yml
- filename: opencart-shipping-methods-api-openapi.yml
  format: yaml
  label: OpenCart Shipping Methods API
  slug: opencart-shipping-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencart/openapi/opencart-shipping-methods-api-openapi.yml
- filename: opencart-subscriptions-api-openapi.yml
  format: yaml
  label: OpenCart Subscriptions API
  slug: opencart-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencart/openapi/opencart-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opencart.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yourstore.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  1 23:59:59 2027 GMT
  host: www.opencart.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 03:15:30 2027 GMT
  host: docs.opencart.com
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
- cert_expires: Jun 15 14:58:04 2027 GMT
  host: yourstore.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenCart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenCart, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenCart
provider_slug: opencart
slug: opencart-domain-security
source_filename: opencart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opencart.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: null\n- host: docs.opencart.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:15:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: yourstore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 14:58:04 2027 GMT\n  hsts: null\ndomains:\n- domain: opencart.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: yourstore.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opencart/security/opencart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Shopping Cart
- Open Source
- Self-Hosted
- Product
- Order
- Customers
- Categories
---
