---
api_specs:
- filename: cellulant-acknowledgement-api-openapi.yml
  format: yaml
  label: Cellulant Acknowledgement API
  slug: cellulant-acknowledgement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cellulant/openapi/cellulant-acknowledgement-api-openapi.yml
- filename: cellulant-authentication-api-openapi.yml
  format: yaml
  label: Cellulant Authentication API
  slug: cellulant-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cellulant/openapi/cellulant-authentication-api-openapi.yml
- filename: cellulant-custom-checkout-api-openapi.yml
  format: yaml
  label: Cellulant Custom Checkout API
  slug: cellulant-custom-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cellulant/openapi/cellulant-custom-checkout-api-openapi.yml
- filename: cellulant-engagement-api-openapi.yml
  format: yaml
  label: Cellulant Engagement API
  slug: cellulant-engagement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cellulant/openapi/cellulant-engagement-api-openapi.yml
- filename: cellulant-express-checkout-api-openapi.yml
  format: yaml
  label: Cellulant Express Checkout API
  slug: cellulant-express-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cellulant/openapi/cellulant-express-checkout-api-openapi.yml
- filename: cellulant-payments-api-openapi.yml
  format: yaml
  label: Cellulant Payments API
  slug: cellulant-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cellulant/openapi/cellulant-payments-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: cellulant.io
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: tingg.africa
  spf: true
hosts:
- cert_expires: Feb 18 18:58:13 2027 GMT
  host: www.cellulant.io
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 14 16:02:55 2027 GMT
  host: developer.tingg.africa
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  5 15:01:48 2027 GMT
  host: docs.tingg.africa
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cellulant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cellulant, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cellulant
provider_slug: cellulant
slug: cellulant-domain-security
source_filename: cellulant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cellulant.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 18:58:13 2027 GMT\n  hsts: null\n- host: developer.tingg.africa\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 16:02:55 2027 GMT\n  hsts: null\n- host: docs.tingg.africa\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 15:01:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cellulant.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: tingg.africa\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cellulant/security/cellulant-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Mobile Money
- Checkout
- Payouts
- Disbursements
- Africa
- Pan-African
- Fintech
- Bank Transfers
- Cards
- Airtime
- Bill Payments
- SMS
- OTP
- Tingg
---
