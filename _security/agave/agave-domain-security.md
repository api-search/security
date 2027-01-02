---
api_specs:
- filename: agave-budgets-api-openapi.yml
  format: yaml
  label: Agave Budgets API
  slug: agave-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-budgets-api-openapi.yml
- filename: agave-contracts-api-openapi.yml
  format: yaml
  label: Agave Contracts API
  slug: agave-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-contracts-api-openapi.yml
- filename: agave-cost-codes-api-openapi.yml
  format: yaml
  label: Agave Cost Codes API
  slug: agave-cost-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-cost-codes-api-openapi.yml
- filename: agave-employees-api-openapi.yml
  format: yaml
  label: Agave Employees API
  slug: agave-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-employees-api-openapi.yml
- filename: agave-invoices-api-openapi.yml
  format: yaml
  label: Agave Invoices API
  slug: agave-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-invoices-api-openapi.yml
- filename: agave-link-sessions-api-openapi.yml
  format: yaml
  label: Agave Link Sessions API
  slug: agave-link-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-link-sessions-api-openapi.yml
- filename: agave-projects-api-openapi.yml
  format: yaml
  label: Agave Projects API
  slug: agave-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-projects-api-openapi.yml
- filename: agave-timesheets-api-openapi.yml
  format: yaml
  label: Agave Timesheets API
  slug: agave-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-timesheets-api-openapi.yml
- filename: agave-vendors-api-openapi.yml
  format: yaml
  label: Agave Vendors API
  slug: agave-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-vendors-api-openapi.yml
- filename: agave-common-api-openapi.yml
  format: yaml
  label: Agave Common API
  slug: agave-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-common-api-openapi.yml
- filename: agave-customer-management-api-openapi.yml
  format: yaml
  label: Agave Customer Management API
  slug: agave-customer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-customer-management-api-openapi.yml
- filename: agave-file-management-api-openapi.yml
  format: yaml
  label: Agave File Management API
  slug: agave-file-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-file-management-api-openapi.yml
- filename: agave-financials-management-api-openapi.yml
  format: yaml
  label: Agave Financials Management API
  slug: agave-financials-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-financials-management-api-openapi.yml
- filename: agave-project-management-api-openapi.yml
  format: yaml
  label: Agave Project Management API
  slug: agave-project-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-project-management-api-openapi.yml
- filename: agave-service-management-api-openapi.yml
  format: yaml
  label: Agave Service Management API
  slug: agave-service-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-service-management-api-openapi.yml
- filename: agave-webhooks-api-openapi.yml
  format: yaml
  label: Agave Webhooks API
  slug: agave-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agaveapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: useagave.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 14:21:50 2027 GMT
  host: docs.agaveapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 11:39:23 2027 GMT
  host: useagave.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: api.agaveapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agave, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Agave
provider_slug: agave
slug: agave-domain-security
source_filename: agave-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.agaveapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:21:50 2027 GMT\n  hsts: false\n- host: useagave.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:39:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.agaveapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: agaveapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: useagave.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agave/security/agave-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Construction
- Integration
- ERP
- Project Management
- Unified API
- iPaaS
- Webhook
- Field Service Management
- Invoicing
---
