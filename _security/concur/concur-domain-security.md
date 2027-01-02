---
api_specs:
- filename: concur-comments-api-openapi.yml
  format: yaml
  label: SAP Concur Comments API
  slug: concur-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-comments-api-openapi.yml
- filename: concur-expense-entries-api-openapi.yml
  format: yaml
  label: SAP Concur Expense Entries API
  slug: concur-expense-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-expense-entries-api-openapi.yml
- filename: concur-group-configurations-api-openapi.yml
  format: yaml
  label: SAP Concur Group Configurations API
  slug: concur-group-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-group-configurations-api-openapi.yml
- filename: concur-payment-batches-api-openapi.yml
  format: yaml
  label: SAP Concur Payment Batches API
  slug: concur-payment-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-payment-batches-api-openapi.yml
- filename: concur-quick-expenses-api-openapi.yml
  format: yaml
  label: SAP Concur Quick Expenses API
  slug: concur-quick-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-quick-expenses-api-openapi.yml
- filename: concur-receipt-images-api-openapi.yml
  format: yaml
  label: SAP Concur Receipt Images API
  slug: concur-receipt-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-receipt-images-api-openapi.yml
- filename: concur-reports-api-openapi.yml
  format: yaml
  label: SAP Concur Reports API
  slug: concur-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-reports-api-openapi.yml
- filename: concur-workflows-api-openapi.yml
  format: yaml
  label: SAP Concur Workflows API
  slug: concur-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-workflows-api-openapi.yml
- filename: concur-allocations-api-openapi.yml
  format: yaml
  label: SAP Concur Allocations API
  slug: concur-allocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-allocations-api-openapi.yml
- filename: concur-expense-reports-api-openapi.yml
  format: yaml
  label: SAP Concur Expense Reports API
  slug: concur-expense-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-expense-reports-api-openapi.yml
- filename: concur-expenses-api-openapi.yml
  format: yaml
  label: SAP Concur Expenses API
  slug: concur-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concur/openapi/concur-expenses-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: concur.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: concursolutions.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
hosts:
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: www.concur.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: developer.concur.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: us.api.concursolutions.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SAP Concur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAP Concur, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SAP Concur
provider_slug: concur
slug: concur-domain-security
source_filename: concur-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.concur.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: developer.concur.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: false\n- host: us.api.concursolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: concur.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ concursolutions.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/concur/security/concur-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Expense Management
- Finance
- Invoices
- SAP
- Travel
- Business Travel
- Financial Services
- Invoice Management
- Travel Management
- Financial Management
- Receipts
- Reimbursement
- Reporting
---
