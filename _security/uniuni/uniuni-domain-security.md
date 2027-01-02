---
api_specs:
- filename: uniuni-batches-api-openapi.yml
  format: yaml
  label: UniUni Batches API
  slug: uniuni-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniuni/openapi/uniuni-batches-api-openapi.yml
- filename: uniuni-labels-api-openapi.yml
  format: yaml
  label: UniUni Labels API
  slug: uniuni-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniuni/openapi/uniuni-labels-api-openapi.yml
- filename: uniuni-shipments-api-openapi.yml
  format: yaml
  label: UniUni Shipments API
  slug: uniuni-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniuni/openapi/uniuni-shipments-api-openapi.yml
- filename: uniuni-tracking-api-openapi.yml
  format: yaml
  label: UniUni Tracking API
  slug: uniuni-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniuni/openapi/uniuni-tracking-api-openapi.yml
- filename: uniuni-webhooks-api-openapi.yml
  format: yaml
  label: UniUni Webhooks API
  slug: uniuni-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uniuni/openapi/uniuni-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uniuni.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - postman
  - twilio
hosts:
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: www.uniuni.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 18:21:05 2027 GMT
  host: help.ship.uniuni.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: api.ship.uniuni.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UniUni Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UniUni, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: UniUni
provider_slug: uniuni
slug: uniuni-domain-security
source_filename: uniuni-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uniuni.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: false\n- host: help.ship.uniuni.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:21:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ship.uniuni.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: uniuni.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uniuni/security/uniuni-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Shipping
- Last Mile Delivery
- E-Commerce
- Tracking
- Delivery
---
