---
api_specs:
- filename: phonepe-checkout-api-openapi.yml
  format: yaml
  label: PhonePe Checkout API
  slug: phonepe-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonepe/openapi/phonepe-checkout-api-openapi.yml
- filename: phonepe-order-status-api-openapi.yml
  format: yaml
  label: PhonePe Order Status API
  slug: phonepe-order-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonepe/openapi/phonepe-order-status-api-openapi.yml
- filename: phonepe-refunds-api-openapi.yml
  format: yaml
  label: PhonePe Refunds API
  slug: phonepe-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonepe/openapi/phonepe-refunds-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: phonepe.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: May 18 10:48:28 2027 GMT
  host: www.phonepe.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 10:48:28 2027 GMT
  host: developer.phonepe.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 10:48:28 2027 GMT
  host: api.phonepe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PhonePe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PhonePe, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PhonePe
provider_slug: phonepe
slug: phonepe-domain-security
source_filename: phonepe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.phonepe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 10:48:28 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: developer.phonepe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 10:48:28 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api.phonepe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 10:48:28 2027 GMT\n  hsts: null\ndomains:\n- domain: phonepe.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - google\n\
  \  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phonepe/security/phonepe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Gateway
- UPI
- QR
- EDC
- App Store
- Fintech
- India
---
