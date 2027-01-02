---
api_specs:
- filename: trovata-payments-api-openapi.yml
  format: yaml
  label: Trovata Payments API
  slug: trovata-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-payments-api-openapi.yml
- filename: trovata-accounts-api-openapi.yml
  format: yaml
  label: Trovata Accounts API
  slug: trovata-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-accounts-api-openapi.yml
- filename: trovata-balances-api-openapi.yml
  format: yaml
  label: Trovata Balances API
  slug: trovata-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-balances-api-openapi.yml
- filename: trovata-exports-api-openapi.yml
  format: yaml
  label: Trovata Exports API
  slug: trovata-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-exports-api-openapi.yml
- filename: trovata-invoices-api-openapi.yml
  format: yaml
  label: Trovata Invoices API
  slug: trovata-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-invoices-api-openapi.yml
- filename: trovata-manual-institutions-api-openapi.yml
  format: yaml
  label: Trovata Manual Institutions API
  slug: trovata-manual-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-manual-institutions-api-openapi.yml
- filename: trovata-reconciliation-api-openapi.yml
  format: yaml
  label: Trovata Reconciliation API
  slug: trovata-reconciliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-reconciliation-api-openapi.yml
- filename: trovata-reports-api-openapi.yml
  format: yaml
  label: Trovata Reports API
  slug: trovata-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-reports-api-openapi.yml
- filename: trovata-transactions-api-openapi.yml
  format: yaml
  label: Trovata Transactions API
  slug: trovata-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trovata.io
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
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: trovata.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trovata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trovata, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trovata
provider_slug: trovata
slug: trovata-domain-security
source_filename: trovata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trovata.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trovata.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trovata/security/trovata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Treasury
- Cash Management
- API Platform
- Fintech
---
