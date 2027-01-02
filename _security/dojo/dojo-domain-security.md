---
api_specs:
- filename: dojo-areas-api-openapi.yml
  format: yaml
  label: Dojo Areas API
  slug: dojo-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-areas-api-openapi.yml
- filename: dojo-capabilities-api-openapi.yml
  format: yaml
  label: Dojo Capabilities API
  slug: dojo-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-capabilities-api-openapi.yml
- filename: dojo-captures-api-openapi.yml
  format: yaml
  label: Dojo Captures API
  slug: dojo-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-captures-api-openapi.yml
- filename: dojo-customers-api-openapi.yml
  format: yaml
  label: Dojo Customers API
  slug: dojo-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-customers-api-openapi.yml
- filename: dojo-events-api-openapi.yml
  format: yaml
  label: Dojo Events API
  slug: dojo-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-events-api-openapi.yml
- filename: dojo-flows-api-openapi.yml
  format: yaml
  label: Dojo Flows API
  slug: dojo-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-flows-api-openapi.yml
- filename: dojo-orders-api-openapi.yml
  format: yaml
  label: Dojo Orders API
  slug: dojo-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-orders-api-openapi.yml
- filename: dojo-parties-api-openapi.yml
  format: yaml
  label: Dojo Parties API
  slug: dojo-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-parties-api-openapi.yml
- filename: dojo-payment-intents-api-openapi.yml
  format: yaml
  label: Dojo Payment intents API
  slug: dojo-payment-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-payment-intents-api-openapi.yml
- filename: dojo-refunds-api-openapi.yml
  format: yaml
  label: Dojo Refunds API
  slug: dojo-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-refunds-api-openapi.yml
- filename: dojo-reservations-api-openapi.yml
  format: yaml
  label: Dojo Reservations API
  slug: dojo-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-reservations-api-openapi.yml
- filename: dojo-reversal-api-openapi.yml
  format: yaml
  label: Dojo Reversal API
  slug: dojo-reversal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-reversal-api-openapi.yml
- filename: dojo-setup-intents-api-openapi.yml
  format: yaml
  label: Dojo Setup intents API
  slug: dojo-setup-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-setup-intents-api-openapi.yml
- filename: dojo-tables-api-openapi.yml
  format: yaml
  label: Dojo Tables API
  slug: dojo-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-tables-api-openapi.yml
- filename: dojo-tap-to-pay-on-iphone-api-openapi.yml
  format: yaml
  label: Dojo Tap to Pay on iPhone API
  slug: dojo-tap-to-pay-on-iphone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-tap-to-pay-on-iphone-api-openapi.yml
- filename: dojo-terminal-sessions-api-openapi.yml
  format: yaml
  label: Dojo Terminal sessions API
  slug: dojo-terminal-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-terminal-sessions-api-openapi.yml
- filename: dojo-terminals-api-openapi.yml
  format: yaml
  label: Dojo Terminals API
  slug: dojo-terminals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-terminals-api-openapi.yml
- filename: dojo-transactions-api-openapi.yml
  format: yaml
  label: Dojo Transactions API
  slug: dojo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-transactions-api-openapi.yml
- filename: dojo-webhooks-api-openapi.yml
  format: yaml
  label: Dojo Webhooks API
  slug: dojo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dojo/openapi/dojo-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dojo.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - slack
  - twilio
hosts:
- cert_expires: Feb 14 16:56:56 2027 GMT
  host: dojo.tech
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun  3 23:59:59 2027 GMT
  host: docs.dojo.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 23:59:59 2027 GMT
  host: api.dojo.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dojo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dojo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dojo
provider_slug: dojo
slug: dojo-domain-security
source_filename: dojo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dojo.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:56:56 2027 GMT\n  hsts: null\n- host: docs.dojo.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 23:59:59 2027 GMT\n  hsts: false\n- host: api.dojo.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dojo.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dojo/security/dojo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- United Kingdom
- Payment Gateway
- Payment Processing
- Acquiring
- Card Payments
- In-Person Payments
- Point-of-Sale
- Webhook
- Real-Time
- Payment Terminals
---
