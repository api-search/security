---
api_specs:
- filename: hyperpay-copyandpay-api-openapi.yml
  format: yaml
  label: HyperPay COPYandPAY API
  slug: hyperpay-copyandpay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperpay/openapi/hyperpay-copyandpay-api-openapi.yml
- filename: hyperpay-payments-api-openapi.yml
  format: yaml
  label: HyperPay Payments API
  slug: hyperpay-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperpay/openapi/hyperpay-payments-api-openapi.yml
- filename: hyperpay-query-api-openapi.yml
  format: yaml
  label: HyperPay Query API
  slug: hyperpay-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperpay/openapi/hyperpay-query-api-openapi.yml
- filename: hyperpay-registrations-api-openapi.yml
  format: yaml
  label: HyperPay Registrations API
  slug: hyperpay-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperpay/openapi/hyperpay-registrations-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: hyperpay.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: oppwa.com
  spf: true
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: www.hyperpay.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 16 21:58:02 2027 GMT
  host: hyperpay.docs.oppwa.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  8 22:56:39 2027 GMT
  host: eu-prod.oppwa.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HyperPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HyperPay, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HyperPay
provider_slug: hyperpay
slug: hyperpay-domain-security
source_filename: hyperpay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hyperpay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: false\n- host: hyperpay.docs.oppwa.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 21:58:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: eu-prod.oppwa.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 22:56:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hyperpay.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: oppwa.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperpay/security/hyperpay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Payment Gateway
- Fintech
- MENA
- Saudi Arabia
- mada
- Apple Pay
- Cards
---
