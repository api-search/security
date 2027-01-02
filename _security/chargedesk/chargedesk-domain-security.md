---
api_specs:
- filename: chargedesk-charges-api-openapi.yml
  format: yaml
  label: ChargeDesk Charges API
  slug: chargedesk-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargedesk/openapi/chargedesk-charges-api-openapi.yml
- filename: chargedesk-customers-api-openapi.yml
  format: yaml
  label: ChargeDesk Customers API
  slug: chargedesk-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargedesk/openapi/chargedesk-customers-api-openapi.yml
- filename: chargedesk-gateway-api-openapi.yml
  format: yaml
  label: ChargeDesk Gateway API
  slug: chargedesk-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargedesk/openapi/chargedesk-gateway-api-openapi.yml
- filename: chargedesk-products-api-openapi.yml
  format: yaml
  label: ChargeDesk Products API
  slug: chargedesk-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargedesk/openapi/chargedesk-products-api-openapi.yml
- filename: chargedesk-subscriptions-api-openapi.yml
  format: yaml
  label: ChargeDesk Subscriptions API
  slug: chargedesk-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargedesk/openapi/chargedesk-subscriptions-api-openapi.yml
- filename: chargedesk-webhooks-api-openapi.yml
  format: yaml
  label: ChargeDesk Webhooks API
  slug: chargedesk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chargedesk/openapi/chargedesk-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: chargedesk.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 22:14:20 2027 GMT
  host: chargedesk.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 25 04:14:33 2027 GMT
  host: api.chargedesk.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ChargeDesk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChargeDesk, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ChargeDesk
provider_slug: chargedesk
slug: chargedesk-domain-security
source_filename: chargedesk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chargedesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 22:14:20 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.chargedesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 04:14:33 2027 GMT\n  hsts: null\ndomains:\n- domain: chargedesk.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chargedesk/security/chargedesk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Payments
- Billing
- Subscription
- Charges
- Refunds
- Customer Management
- Payment Gateway
- Helpdesk Integration
- REST API
---
