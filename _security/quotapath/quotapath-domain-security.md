---
api_specs:
- filename: quotapath-data-api-openapi.yml
  format: yaml
  label: QuotaPath Data API
  slug: quotapath-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotapath/openapi/quotapath-data-api-openapi.yml
- filename: quotapath-deal-api-openapi.yml
  format: yaml
  label: QuotaPath Deal API
  slug: quotapath-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotapath/openapi/quotapath-deal-api-openapi.yml
- filename: quotapath-path-api-openapi.yml
  format: yaml
  label: QuotaPath Path API
  slug: quotapath-path-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotapath/openapi/quotapath-path-api-openapi.yml
- filename: quotapath-payout-api-openapi.yml
  format: yaml
  label: QuotaPath Payout API
  slug: quotapath-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotapath/openapi/quotapath-payout-api-openapi.yml
- filename: quotapath-plan-api-openapi.yml
  format: yaml
  label: QuotaPath Plan API
  slug: quotapath-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotapath/openapi/quotapath-plan-api-openapi.yml
- filename: quotapath-team-api-openapi.yml
  format: yaml
  label: QuotaPath Team API
  slug: quotapath-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotapath/openapi/quotapath-team-api-openapi.yml
- filename: quotapath-user-api-openapi.yml
  format: yaml
  label: QuotaPath User API
  slug: quotapath-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotapath/openapi/quotapath-user-api-openapi.yml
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
  domain: quotapath.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 21 19:46:10 2027 GMT
  host: www.quotapath.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 04:43:03 2027 GMT
  host: api.quotapath.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: QuotaPath Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuotaPath, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: QuotaPath
provider_slug: quotapath
slug: quotapath-domain-security
source_filename: quotapath-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quotapath.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 19:46:10 2027 GMT\n  hsts: false\n- host: api.quotapath.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 04:43:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quotapath.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quotapath/security/quotapath-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sales Commissions
- Compensation Management
- Sales Operations
- Revenue Operations
- Finance
- Payouts
- CRM Integration
- Payroll
---
