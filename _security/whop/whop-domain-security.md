---
api_specs:
- filename: whop-asyncapi.yml
  format: yaml
  label: Whop Realtime WebSocket API
  slug: whop-realtime-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/whop/asyncapi/whop-asyncapi.yml
- filename: whop-checkout-configurations-api-openapi.yml
  format: yaml
  label: Whop Checkout Configurations API
  slug: whop-checkout-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whop/openapi/whop-checkout-configurations-api-openapi.yml
- filename: whop-companies-api-openapi.yml
  format: yaml
  label: Whop Companies API
  slug: whop-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whop/openapi/whop-companies-api-openapi.yml
- filename: whop-memberships-api-openapi.yml
  format: yaml
  label: Whop Memberships API
  slug: whop-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whop/openapi/whop-memberships-api-openapi.yml
- filename: whop-payments-api-openapi.yml
  format: yaml
  label: Whop Payments API
  slug: whop-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whop/openapi/whop-payments-api-openapi.yml
- filename: whop-plans-api-openapi.yml
  format: yaml
  label: Whop Plans API
  slug: whop-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whop/openapi/whop-plans-api-openapi.yml
- filename: whop-products-api-openapi.yml
  format: yaml
  label: Whop Products API
  slug: whop-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whop/openapi/whop-products-api-openapi.yml
- filename: whop-promo-codes-api-openapi.yml
  format: yaml
  label: Whop Promo Codes API
  slug: whop-promo-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whop/openapi/whop-promo-codes-api-openapi.yml
- filename: whop-transfers-api-openapi.yml
  format: yaml
  label: Whop Transfers API
  slug: whop-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whop/openapi/whop-transfers-api-openapi.yml
- filename: whop-users-api-openapi.yml
  format: yaml
  label: Whop Users API
  slug: whop-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whop/openapi/whop-users-api-openapi.yml
- filename: whop-webhooks-api-openapi.yml
  format: yaml
  label: Whop Webhooks API
  slug: whop-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whop/openapi/whop-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: whop.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 07:36:23 2027 GMT
  host: whop.com
  hsts: false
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
- cert_expires: Feb 21 22:07:44 2027 GMT
  host: docs.whop.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 25 07:36:23 2027 GMT
  host: api.whop.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Whop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whop, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Whop
provider_slug: whop
slug: whop-domain-security
source_filename: whop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 07:36:23 2027 GMT\n  hsts: false\n- host: docs.whop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 22:07:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.whop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 07:36:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: whop.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whop/security/whop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Membership
- Payments
- Checkout
- Creator Economy
- Marketplace
- Digital Products
- Access Control
- Commerce
- Real-Time
---
