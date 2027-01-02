---
api_specs:
- filename: shippo-addresses-api-openapi.yml
  format: yaml
  label: Shippo Addresses API
  slug: shippo-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippo/openapi/shippo-addresses-api-openapi.yml
- filename: shippo-carrier-accounts-api-openapi.yml
  format: yaml
  label: Shippo Carrier Accounts API
  slug: shippo-carrier-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippo/openapi/shippo-carrier-accounts-api-openapi.yml
- filename: shippo-parcels-api-openapi.yml
  format: yaml
  label: Shippo Parcels API
  slug: shippo-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippo/openapi/shippo-parcels-api-openapi.yml
- filename: shippo-rates-api-openapi.yml
  format: yaml
  label: Shippo Rates API
  slug: shippo-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippo/openapi/shippo-rates-api-openapi.yml
- filename: shippo-refunds-api-openapi.yml
  format: yaml
  label: Shippo Refunds API
  slug: shippo-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippo/openapi/shippo-refunds-api-openapi.yml
- filename: shippo-shipments-api-openapi.yml
  format: yaml
  label: Shippo Shipments API
  slug: shippo-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippo/openapi/shippo-shipments-api-openapi.yml
- filename: shippo-tracking-api-openapi.yml
  format: yaml
  label: Shippo Tracking API
  slug: shippo-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippo/openapi/shippo-tracking-api-openapi.yml
- filename: shippo-transactions-api-openapi.yml
  format: yaml
  label: Shippo Transactions API
  slug: shippo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippo/openapi/shippo-transactions-api-openapi.yml
- filename: shippo-webhooks-api-openapi.yml
  format: yaml
  label: Shippo Webhooks API
  slug: shippo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippo/openapi/shippo-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: goshippo.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - miro
  - postman
  - slack
hosts:
- cert_expires: Feb  1 22:47:18 2027 GMT
  host: goshippo.com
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
- cert_expires: Feb  9 17:23:57 2027 GMT
  host: docs.goshippo.com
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
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: api.goshippo.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shippo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shippo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Shippo
provider_slug: shippo
slug: shippo-domain-security
source_filename: shippo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: goshippo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 22:47:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.goshippo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:23:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.goshippo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: goshippo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - miro\n  - postman\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shippo/security/shippo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Labels
- Logistics
- Returns
- Shipping
- Tracking
---
