---
api_specs:
- filename: tango-accounts-api-openapi.yml
  format: yaml
  label: Tango Accounts API
  slug: tango-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango/openapi/tango-accounts-api-openapi.yml
- filename: tango-catalog-api-openapi.yml
  format: yaml
  label: Tango Catalog API
  slug: tango-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango/openapi/tango-catalog-api-openapi.yml
- filename: tango-customers-api-openapi.yml
  format: yaml
  label: Tango Customers API
  slug: tango-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango/openapi/tango-customers-api-openapi.yml
- filename: tango-digital-templates-api-openapi.yml
  format: yaml
  label: Tango Digital Templates API
  slug: tango-digital-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango/openapi/tango-digital-templates-api-openapi.yml
- filename: tango-funding-api-openapi.yml
  format: yaml
  label: Tango Funding API
  slug: tango-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango/openapi/tango-funding-api-openapi.yml
- filename: tango-line-items-api-openapi.yml
  format: yaml
  label: Tango Line Items API
  slug: tango-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango/openapi/tango-line-items-api-openapi.yml
- filename: tango-low-balance-alerts-api-openapi.yml
  format: yaml
  label: Tango Low Balance Alerts API
  slug: tango-low-balance-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango/openapi/tango-low-balance-alerts-api-openapi.yml
- filename: tango-orders-api-openapi.yml
  format: yaml
  label: Tango Orders API
  slug: tango-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango/openapi/tango-orders-api-openapi.yml
- filename: tango-reference-data-api-openapi.yml
  format: yaml
  label: Tango Reference Data API
  slug: tango-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tango/openapi/tango-reference-data-api-openapi.yml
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
name: Tango Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tango, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tango
provider_slug: tango
slug: tango-domain-security
source_filename: tango-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tangocard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:12:00 2027 GMT\n  hsts: false\n- host: developers.tangocard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:40:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tangocard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tangocard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  -\
  \ facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tango/security/tango-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Catalog Management
- Digital Rewards
- Gift Cards
- Incentives
- Loyalty
- Rewards As A Service
- Loyalty & Incentives
---
