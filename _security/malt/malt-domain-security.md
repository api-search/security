---
api_specs:
- filename: malt-fee-invoices-api-openapi.yml
  format: yaml
  label: Malt Fee Invoices API
  slug: malt-fee-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malt/openapi/malt-fee-invoices-api-openapi.yml
- filename: malt-invoices-api-openapi.yml
  format: yaml
  label: Malt Invoices API
  slug: malt-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malt/openapi/malt-invoices-api-openapi.yml
- filename: malt-payments-api-openapi.yml
  format: yaml
  label: Malt Payments API
  slug: malt-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malt/openapi/malt-payments-api-openapi.yml
- filename: malt-scim-api-openapi.yml
  format: yaml
  label: Malt SCIM API
  slug: malt-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malt/openapi/malt-scim-api-openapi.yml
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
  domain: malt.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - slack
hosts:
- cert_expires: Mar 16 12:00:03 2027 GMT
  host: www.malt.com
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
- cert_expires: Mar 16 23:32:15 2027 GMT
  host: api.malt.com
  hsts: true
  hsts_max_age: 315360000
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
name: Malt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Malt, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Malt
provider_slug: malt
slug: malt-domain-security
source_filename: malt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.malt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 12:00:03 2027 GMT\n  hsts: null\n- host: api.malt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:32:15 2027 GMT\n  hsts: true\n  hsts_max_age: 315360000\ndomains:\n- domain: malt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/malt/security/malt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Freelance Marketplace
- Freelance Management System
- Talent Marketplace
- Workforce Management
- Contingent Workforce
- Invoicing
- Payments
- SCIM
- Identity Provisioning
- Procurement
- Future Of Work
- France
- Europe
---
