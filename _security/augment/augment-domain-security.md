---
api_specs:
- filename: augment-api-key-api-openapi.yml
  format: yaml
  label: Augment API Key API
  slug: augment-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-api-key-api-openapi.yml
- filename: augment-carrier-management-api-openapi.yml
  format: yaml
  label: Augment Carrier Management API
  slug: augment-carrier-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-carrier-management-api-openapi.yml
- filename: augment-carrier-support-api-openapi.yml
  format: yaml
  label: Augment Carrier Support API
  slug: augment-carrier-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-carrier-support-api-openapi.yml
- filename: augment-load-management-api-openapi.yml
  format: yaml
  label: Augment Load Management API
  slug: augment-load-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-load-management-api-openapi.yml
- filename: augment-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Augment Webhook Endpoints API
  slug: augment-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-webhook-endpoints-api-openapi.yml
- filename: augment-webhook-event-subscriptions-api-openapi.yml
  format: yaml
  label: Augment Webhook Event Subscriptions API
  slug: augment-webhook-event-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-webhook-event-subscriptions-api-openapi.yml
- filename: augment-csv-imports-api-openapi.yml
  format: yaml
  label: Augment CSV Imports API
  slug: augment-csv-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-csv-imports-api-openapi.yml
- filename: augment-facility-management-api-openapi.yml
  format: yaml
  label: Augment Facility Management API
  slug: augment-facility-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-facility-management-api-openapi.yml
- filename: augment-purchase-order-management-api-openapi.yml
  format: yaml
  label: Augment Purchase Order Management API
  slug: augment-purchase-order-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-purchase-order-management-api-openapi.yml
- filename: augment-quote-management-api-openapi.yml
  format: yaml
  label: Augment Quote Management API
  slug: augment-quote-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-quote-management-api-openapi.yml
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
  domain: goaugment.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - twilio
  - zoom
hosts:
- cert_expires: Jan 17 21:58:12 2027 GMT
  host: goaugment.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 15:08:38 2027 GMT
  host: apidocs.goaugment.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: api.prod.goaugment.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Augment Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Augment, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Augment
provider_slug: augment
slug: augment-domain-security
source_filename: augment-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: goaugment.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 21:58:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.goaugment.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:08:38 2027 GMT\n  hsts: false\n- host: api.prod.goaugment.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: goaugment.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - twilio\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/augment/security/augment-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Freight
- Supply Chain
- Transportation
- Webhook
- Artificial Intelligence
- Automation
---
