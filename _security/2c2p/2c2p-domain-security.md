---
api_specs:
- filename: 2c2p-do-payment-api-openapi.yml
  format: yaml
  label: 2C2P Do Payment API
  slug: 2c2p-do-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2c2p/openapi/2c2p-do-payment-api-openapi.yml
- filename: 2c2p-exchange-rate-api-openapi.yml
  format: yaml
  label: 2C2P Exchange Rate API
  slug: 2c2p-exchange-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2c2p/openapi/2c2p-exchange-rate-api-openapi.yml
- filename: 2c2p-inquiry-api-openapi.yml
  format: yaml
  label: 2C2P Inquiry API
  slug: 2c2p-inquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2c2p/openapi/2c2p-inquiry-api-openapi.yml
- filename: 2c2p-maintenance-api-openapi.yml
  format: yaml
  label: 2C2P Maintenance API
  slug: 2c2p-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2c2p/openapi/2c2p-maintenance-api-openapi.yml
- filename: 2c2p-payment-option-api-openapi.yml
  format: yaml
  label: 2C2P Payment Option API
  slug: 2c2p-payment-option-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2c2p/openapi/2c2p-payment-option-api-openapi.yml
- filename: 2c2p-payment-token-api-openapi.yml
  format: yaml
  label: 2C2P Payment Token API
  slug: 2c2p-payment-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2c2p/openapi/2c2p-payment-token-api-openapi.yml
- filename: 2c2p-tokens-api-openapi.yml
  format: yaml
  label: 2C2P Tokens API
  slug: 2c2p-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2c2p/openapi/2c2p-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "thaidigitalid.com"
  - 0 issue "thawte.com"
  - 0 issue "visa.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 2c2p.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Apr 11 06:04:02 2027 GMT
  host: www.2c2p.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 16:29:09 2027 GMT
  host: developer.2c2p.com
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
- cert_expires: Apr 19 08:21:29 2027 GMT
  host: pgw.2c2p.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 2C2P Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 2C2P, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 2C2P
provider_slug: 2c2p
slug: 2c2p-domain-security
source_filename: 2c2p-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.2c2p.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 06:04:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.2c2p.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 16:29:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pgw.2c2p.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 19 08:21:29 2027 GMT\n  hsts: null\ndomains:\n- domain: 2c2p.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"thaidigitalid.com\"\n  - 0 issue \"thawte.com\"\n  - 0 issue \"visa.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/2c2p/security/2c2p-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Gateway
- Southeast Asia
- Singapore
- Thailand
- Cards
- Digital Wallet
- Payment Token
- Cross-Border
- Fintech
---
