---
api_specs:
- filename: finch-connect-api-openapi.yml
  format: yaml
  label: Finch Connect API
  slug: finch-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-connect-api-openapi.yml
- filename: finch-benefits-api-openapi.yml
  format: yaml
  label: Finch Benefits API
  slug: finch-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-benefits-api-openapi.yml
- filename: finch-deductions-api-openapi.yml
  format: yaml
  label: Finch Deductions API
  slug: finch-deductions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-deductions-api-openapi.yml
- filename: finch-documents-api-openapi.yml
  format: yaml
  label: Finch Documents API
  slug: finch-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-documents-api-openapi.yml
- filename: finch-management-api-openapi.yml
  format: yaml
  label: Finch Management API
  slug: finch-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-management-api-openapi.yml
- filename: finch-organization-api-openapi.yml
  format: yaml
  label: Finch Organization API
  slug: finch-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-organization-api-openapi.yml
- filename: finch-payroll-api-openapi.yml
  format: yaml
  label: Finch Payroll API
  slug: finch-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-payroll-api-openapi.yml
- filename: finch-sandbox-api-openapi.yml
  format: yaml
  label: Finch Sandbox API
  slug: finch-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-sandbox-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tryfinch.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Jan 23 04:08:15 2027 GMT
  host: www.tryfinch.com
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
- cert_expires: Jun  7 00:20:20 2027 GMT
  host: api.tryfinch.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Finch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Finch
provider_slug: finch
slug: finch-domain-security
source_filename: finch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tryfinch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:08:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tryfinch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 00:20:20 2027 GMT\n  hsts: null\ndomains:\n- domain: tryfinch.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finch/security/finch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Employment
- HRIS
- Payroll
- Benefits
- Human Resources
- Unified API
- Workforce
- Integration
- Employee Benefits
---
