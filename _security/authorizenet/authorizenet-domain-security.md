---
api_specs:
- filename: authorizenet-transactions-api-openapi.yml
  format: yaml
  label: Authorize.net Transactions API
  slug: authorizenet-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/authorizenet/openapi/authorizenet-transactions-api-openapi.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:hostmaster@visa.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: authorize.net
  spf: true
hosts:
- cert_expires: Apr  5 05:27:51 2027 GMT
  host: www.authorize.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  5 19:49:37 2027 GMT
  host: developer.authorize.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: api.authorize.net
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Authorize.net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Authorize.net, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Authorize.net
provider_slug: authorizenet
slug: authorizenet-domain-security
source_filename: authorizenet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.authorize.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 05:27:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.authorize.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 19:49:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.authorize.net\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: authorize.net\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:hostmaster@visa.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/authorizenet/security/authorizenet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Payment Gateway
- Credit Cards
- E-Commerce
- Recurring Billing
- Fraud Prevention
- Webhook
- Financial Services
---
