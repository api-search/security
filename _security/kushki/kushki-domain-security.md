---
api_specs:
- filename: kushki-subscriptions-api-openapi.yml
  format: yaml
  label: Kushki Subscriptions API
  slug: kushki-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-subscriptions-api-openapi.yml
- filename: kushki-payouts-api-openapi.yml
  format: yaml
  label: Kushki Payouts API
  slug: kushki-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-payouts-api-openapi.yml
- filename: kushki-branches-api-openapi.yml
  format: yaml
  label: Kushki Branches API
  slug: kushki-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-branches-api-openapi.yml
- filename: kushki-card-present-charges-api-openapi.yml
  format: yaml
  label: Kushki Card Present Charges API
  slug: kushki-card-present-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-card-present-charges-api-openapi.yml
- filename: kushki-cash-api-openapi.yml
  format: yaml
  label: Kushki Cash API
  slug: kushki-cash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-cash-api-openapi.yml
- filename: kushki-charges-api-openapi.yml
  format: yaml
  label: Kushki Charges API
  slug: kushki-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-charges-api-openapi.yml
- filename: kushki-pre-authorization-api-openapi.yml
  format: yaml
  label: Kushki Pre-Authorization API
  slug: kushki-pre-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-pre-authorization-api-openapi.yml
- filename: kushki-terminals-api-openapi.yml
  format: yaml
  label: Kushki Terminals API
  slug: kushki-terminals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-terminals-api-openapi.yml
- filename: kushki-tokens-api-openapi.yml
  format: yaml
  label: Kushki Tokens API
  slug: kushki-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-tokens-api-openapi.yml
- filename: kushki-transfer-api-openapi.yml
  format: yaml
  label: Kushki Transfer API
  slug: kushki-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-transfer-api-openapi.yml
- filename: kushki-voids-and-refunds-api-openapi.yml
  format: yaml
  label: Kushki Voids and Refunds API
  slug: kushki-voids-and-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kushki/openapi/kushki-voids-and-refunds-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: kushkipagos.com
  spf: true
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: kushki.com
  spf: true
hosts:
- cert_expires: Apr 21 05:53:44 2027 GMT
  host: www.kushkipagos.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 21 05:53:44 2027 GMT
  host: kushkipagos.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 25 20:35:37 2027 GMT
  host: docs.kushki.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kushki Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kushki, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Kushki
provider_slug: kushki
slug: kushki-domain-security
source_filename: kushki-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kushkipagos.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 05:53:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: kushkipagos.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 05:53:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kushki.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:35:37 2027 GMT\n  hsts: false\ndomains:\n- domain: kushkipagos.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: kushki.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n\
  \  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kushki/security/kushki-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Latin America
- Andean Region
- Card Payments
- Subscription
- Cash
- Bank Transfers
- Payouts
- PSE
- Webpay
- SPEI
- Pix
- OXXO
- Pago Efectivo
- Fintech
- Ecuador
- Colombia
- Peru
- Chile
- Mexico
- Brazil
---
