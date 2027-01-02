---
api_specs:
- filename: stubben-edge-credit-notes-api-openapi.yml
  format: yaml
  label: Stubben Edge Credit Notes API
  slug: stubben-edge-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-credit-notes-api-openapi.yml
- filename: stubben-edge-entities-api-openapi.yml
  format: yaml
  label: Stubben Edge Entities API
  slug: stubben-edge-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-entities-api-openapi.yml
- filename: stubben-edge-entity-bank-accounts-api-openapi.yml
  format: yaml
  label: Stubben Edge Entity Bank Accounts API
  slug: stubben-edge-entity-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-entity-bank-accounts-api-openapi.yml
- filename: stubben-edge-finance-document-generator-api-api-openapi.yml
  format: yaml
  label: Stubben Edge Finance Document Generator API
  slug: stubben-edge-finance-document-generator-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-finance-document-generator-api-api-openapi.yml
- filename: stubben-edge-health-api-openapi.yml
  format: yaml
  label: Stubben Edge Health API
  slug: stubben-edge-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-health-api-openapi.yml
- filename: stubben-edge-invoices-api-openapi.yml
  format: yaml
  label: Stubben Edge Invoices API
  slug: stubben-edge-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-invoices-api-openapi.yml
- filename: stubben-edge-statements-api-openapi.yml
  format: yaml
  label: Stubben Edge Statements API
  slug: stubben-edge-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubben-edge/openapi/stubben-edge-statements-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stubbenedge.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 04:41:05 2027 GMT
  host: www.stubbenedge.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stubben Edge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stubben Edge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Stubben Edge
provider_slug: stubben-edge
slug: stubben-edge-domain-security
source_filename: stubben-edge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stubbenedge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 04:41:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stubbenedge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stubben-edge/security/stubben-edge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- Insurance
- Savings
- Investment
- Brokerage
- Financial Services
---
