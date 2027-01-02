---
api_specs:
- filename: leaseaccelerator-documents-api-openapi.yml
  format: yaml
  label: LeaseAccelerator Documents API
  slug: leaseaccelerator-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseaccelerator/openapi/leaseaccelerator-documents-api-openapi.yml
- filename: leaseaccelerator-events-api-openapi.yml
  format: yaml
  label: LeaseAccelerator Events API
  slug: leaseaccelerator-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseaccelerator/openapi/leaseaccelerator-events-api-openapi.yml
- filename: leaseaccelerator-financials-api-openapi.yml
  format: yaml
  label: LeaseAccelerator Financials API
  slug: leaseaccelerator-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseaccelerator/openapi/leaseaccelerator-financials-api-openapi.yml
- filename: leaseaccelerator-portfolio-api-openapi.yml
  format: yaml
  label: LeaseAccelerator Portfolio API
  slug: leaseaccelerator-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseaccelerator/openapi/leaseaccelerator-portfolio-api-openapi.yml
- filename: leaseaccelerator-process-status-api-openapi.yml
  format: yaml
  label: LeaseAccelerator Process Status API
  slug: leaseaccelerator-process-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseaccelerator/openapi/leaseaccelerator-process-status-api-openapi.yml
- filename: leaseaccelerator-reference-data-api-openapi.yml
  format: yaml
  label: LeaseAccelerator Reference Data API
  slug: leaseaccelerator-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseaccelerator/openapi/leaseaccelerator-reference-data-api-openapi.yml
- filename: leaseaccelerator-reporting-api-openapi.yml
  format: yaml
  label: LeaseAccelerator Reporting API
  slug: leaseaccelerator-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseaccelerator/openapi/leaseaccelerator-reporting-api-openapi.yml
- filename: leaseaccelerator-search-api-openapi.yml
  format: yaml
  label: LeaseAccelerator Search API
  slug: leaseaccelerator-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseaccelerator/openapi/leaseaccelerator-search-api-openapi.yml
- filename: leaseaccelerator-user-provisioning-api-openapi.yml
  format: yaml
  label: LeaseAccelerator User Provisioning API
  slug: leaseaccelerator-user-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leaseaccelerator/openapi/leaseaccelerator-user-provisioning-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: insightsoftware.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: leaseaccelerator.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  7 18:17:45 2027 GMT
  host: insightsoftware.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:48:10 2027 GMT
  host: docs-leaseaccelerator.insightsoftware.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: www.leaseaccelerator.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LeaseAccelerator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LeaseAccelerator, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LeaseAccelerator
provider_slug: leaseaccelerator
slug: leaseaccelerator-domain-security
source_filename: leaseaccelerator-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: insightsoftware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:17:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs-leaseaccelerator.insightsoftware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:48:10 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: www.leaseaccelerator.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: insightsoftware.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: leaseaccelerator.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leaseaccelerator/security/leaseaccelerator-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Lease Accounting
- Lease Administration
- Financial Reporting
- Enterprise Software
- Accounting
- Real Estate
- Asset Management
- ERP Integration
- Compliance
---
