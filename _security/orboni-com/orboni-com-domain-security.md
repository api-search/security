---
api_specs:
- filename: orboni-com-checkout-sessions-api-openapi.yml
  format: yaml
  label: Orboni Checkout Sessions API
  slug: orboni-com-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-checkout-sessions-api-openapi.yml
- filename: orboni-com-currencies-api-openapi.yml
  format: yaml
  label: Orboni Currencies API
  slug: orboni-com-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-currencies-api-openapi.yml
- filename: orboni-com-events-api-openapi.yml
  format: yaml
  label: Orboni Events API
  slug: orboni-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-events-api-openapi.yml
- filename: orboni-com-payment-links-api-openapi.yml
  format: yaml
  label: Orboni Payment Links API
  slug: orboni-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-payment-links-api-openapi.yml
- filename: orboni-com-payment-methods-api-openapi.yml
  format: yaml
  label: Orboni Payment Methods API
  slug: orboni-com-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-payment-methods-api-openapi.yml
- filename: orboni-com-refunds-api-openapi.yml
  format: yaml
  label: Orboni Refunds API
  slug: orboni-com-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-refunds-api-openapi.yml
- filename: orboni-com-webhooks-api-openapi.yml
  format: yaml
  label: Orboni Webhooks API
  slug: orboni-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orboni.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 13:55:32 2027 GMT
  host: orboni.com
  hsts: true
  hsts_max_age: 31536000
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
name: Orboni Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orboni, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Orboni
provider_slug: orboni-com
slug: orboni-com-domain-security
source_filename: orboni-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orboni.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:55:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: orboni.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orboni-com/security/orboni-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Checkout
- Crypto Payments
- Non-custodial
- Online Payments
- Payment Gateway
- Webhook
---
