---
api_specs:
- filename: oracle-financials-chart-of-accounts-api-openapi.yml
  format: yaml
  label: Oracle Financials Chart of Accounts API
  slug: oracle-financials-chart-of-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-chart-of-accounts-api-openapi.yml
- filename: oracle-financials-currency-rates-api-openapi.yml
  format: yaml
  label: Oracle Financials Currency Rates API
  slug: oracle-financials-currency-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-currency-rates-api-openapi.yml
- filename: oracle-financials-accounting-periods-api-openapi.yml
  format: yaml
  label: Oracle Financials Accounting Periods API
  slug: oracle-financials-accounting-periods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-accounting-periods-api-openapi.yml
- filename: oracle-financials-cash-management-api-openapi.yml
  format: yaml
  label: Oracle Financials Cash Management API
  slug: oracle-financials-cash-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-cash-management-api-openapi.yml
- filename: oracle-financials-erp-integrations-api-openapi.yml
  format: yaml
  label: Oracle Financials ERP Integrations API
  slug: oracle-financials-erp-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-erp-integrations-api-openapi.yml
- filename: oracle-financials-fixed-assets-api-openapi.yml
  format: yaml
  label: Oracle Financials Fixed Assets API
  slug: oracle-financials-fixed-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-fixed-assets-api-openapi.yml
- filename: oracle-financials-general-ledger-api-openapi.yml
  format: yaml
  label: Oracle Financials General Ledger API
  slug: oracle-financials-general-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-general-ledger-api-openapi.yml
- filename: oracle-financials-intercompany-api-openapi.yml
  format: yaml
  label: Oracle Financials Intercompany API
  slug: oracle-financials-intercompany-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-intercompany-api-openapi.yml
- filename: oracle-financials-ledger-options-api-openapi.yml
  format: yaml
  label: Oracle Financials Ledger Options API
  slug: oracle-financials-ledger-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-ledger-options-api-openapi.yml
- filename: oracle-financials-payables-api-openapi.yml
  format: yaml
  label: Oracle Financials Payables API
  slug: oracle-financials-payables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-payables-api-openapi.yml
- filename: oracle-financials-receivables-api-openapi.yml
  format: yaml
  label: Oracle Financials Receivables API
  slug: oracle-financials-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-receivables-api-openapi.yml
- filename: oracle-financials-budgetary-control-api-openapi.yml
  format: yaml
  label: Oracle Financials Budgetary Control API
  slug: oracle-financials-budgetary-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-budgetary-control-api-openapi.yml
- filename: oracle-financials-journal-batches-api-openapi.yml
  format: yaml
  label: Oracle Financials Journal Batches API
  slug: oracle-financials-journal-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-journal-batches-api-openapi.yml
- filename: oracle-financials-ledger-balances-api-openapi.yml
  format: yaml
  label: Oracle Financials Ledger Balances API
  slug: oracle-financials-ledger-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-financials/openapi/oracle-financials-ledger-balances-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oracle.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - webex
  - zoom
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "symantec.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oraclecloud.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: www.oracle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: docs.oracle.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: your-instance.fa.us2.oraclecloud.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Oracle Financials Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oracle Financials, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Oracle Financials
provider_slug: oracle-financials
slug: oracle-financials-domain-security
source_filename: oracle-financials-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.oracle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.oracle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: false\n- host: your-instance.fa.us2.oraclecloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: oracle.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - webex\n  - zoom\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: oraclecloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"symantec.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oracle-financials/security/oracle-financials-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Accounts Payable
- Accounts Receivable
- Cash Management
- ERP
- Expense Management
- Financial Management
- General Ledger
---
