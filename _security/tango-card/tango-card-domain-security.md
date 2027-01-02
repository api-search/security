---
api_specs:
- filename: tango-card-accounts-api-openapi.yml
  format: yaml
  label: Tango Card Accounts API
  slug: tango-card-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-accounts-api-openapi.yml
- filename: tango-card-brand-categories-api-openapi.yml
  format: yaml
  label: Tango Card Brand Categories API
  slug: tango-card-brand-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-brand-categories-api-openapi.yml
- filename: tango-card-catalog-api-openapi.yml
  format: yaml
  label: Tango Card Catalog API
  slug: tango-card-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-catalog-api-openapi.yml
- filename: tango-card-choice-products-api-openapi.yml
  format: yaml
  label: Tango Card Choice Products API
  slug: tango-card-choice-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-choice-products-api-openapi.yml
- filename: tango-card-countries-currencies-api-openapi.yml
  format: yaml
  label: Tango Card Countries & Currencies API
  slug: tango-card-countries-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-countries-currencies-api-openapi.yml
- filename: tango-card-credential-types-api-openapi.yml
  format: yaml
  label: Tango Card Credential Types API
  slug: tango-card-credential-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-credential-types-api-openapi.yml
- filename: tango-card-customers-api-openapi.yml
  format: yaml
  label: Tango Card Customers API
  slug: tango-card-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-customers-api-openapi.yml
- filename: tango-card-digital-templates-api-openapi.yml
  format: yaml
  label: Tango Card Digital Templates API
  slug: tango-card-digital-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-digital-templates-api-openapi.yml
- filename: tango-card-exchange-rates-api-openapi.yml
  format: yaml
  label: Tango Card Exchange Rates API
  slug: tango-card-exchange-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-exchange-rates-api-openapi.yml
- filename: tango-card-fund-management-api-openapi.yml
  format: yaml
  label: Tango Card Fund Management API
  slug: tango-card-fund-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-fund-management-api-openapi.yml
- filename: tango-card-line-items-api-openapi.yml
  format: yaml
  label: Tango Card Line Items API
  slug: tango-card-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-line-items-api-openapi.yml
- filename: tango-card-low-balance-alerts-api-openapi.yml
  format: yaml
  label: Tango Card Low Balance Alerts API
  slug: tango-card-low-balance-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-low-balance-alerts-api-openapi.yml
- filename: tango-card-orders-api-openapi.yml
  format: yaml
  label: Tango Card Orders API
  slug: tango-card-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango-card/openapi/tango-card-orders-api-openapi.yml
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
  domain: tangocard.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 17 20:12:00 2027 GMT
  host: www.tangocard.com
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
- cert_expires: Jan 28 20:40:56 2027 GMT
  host: developers.tangocard.com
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
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: api.tangocard.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tango Card Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tango Card, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tango Card
provider_slug: tango-card
slug: tango-card-domain-security
source_filename: tango-card-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tangocard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:12:00 2027 GMT\n  hsts: false\n- host: developers.tangocard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:40:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tangocard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tangocard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  -\
  \ facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tango-card/security/tango-card-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gift Cards
- Rewards
- Incentives
- Digital Rewards
- Prepaid Cards
- Payments
- Loyalty
- Loyalty & Incentives
---
