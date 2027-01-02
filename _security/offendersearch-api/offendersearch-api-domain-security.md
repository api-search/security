---
api_specs:
- filename: offendersearch-api-account-api-openapi.yml
  format: yaml
  label: Offendersearch API Account API
  slug: offendersearch-api-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-account-api-openapi.yml
- filename: offendersearch-api-admin-api-openapi.yml
  format: yaml
  label: Offendersearch API Admin API
  slug: offendersearch-api-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-admin-api-openapi.yml
- filename: offendersearch-api-auth-api-openapi.yml
  format: yaml
  label: Offendersearch API Auth API
  slug: offendersearch-api-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-auth-api-openapi.yml
- filename: offendersearch-api-batch-api-openapi.yml
  format: yaml
  label: Offendersearch API Batch API
  slug: offendersearch-api-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-batch-api-openapi.yml
- filename: offendersearch-api-billing-api-openapi.yml
  format: yaml
  label: Offendersearch API Billing API
  slug: offendersearch-api-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-billing-api-openapi.yml
- filename: offendersearch-api-compat-api-openapi.yml
  format: yaml
  label: Offendersearch API Compat API
  slug: offendersearch-api-compat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-compat-api-openapi.yml
- filename: offendersearch-api-keys-api-openapi.yml
  format: yaml
  label: Offendersearch API Keys API
  slug: offendersearch-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-keys-api-openapi.yml
- filename: offendersearch-api-proof-docs-api-openapi.yml
  format: yaml
  label: Offendersearch API Proof Docs API
  slug: offendersearch-api-proof-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-proof-docs-api-openapi.yml
- filename: offendersearch-api-records-api-openapi.yml
  format: yaml
  label: Offendersearch API Records API
  slug: offendersearch-api-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-records-api-openapi.yml
- filename: offendersearch-api-report-api-openapi.yml
  format: yaml
  label: Offendersearch API Report API
  slug: offendersearch-api-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-report-api-openapi.yml
- filename: offendersearch-api-search-api-openapi.yml
  format: yaml
  label: Offendersearch API Search API
  slug: offendersearch-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-search-api-openapi.yml
- filename: offendersearch-api-searches-api-openapi.yml
  format: yaml
  label: Offendersearch API Searches API
  slug: offendersearch-api-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-searches-api-openapi.yml
- filename: offendersearch-api-sources-api-openapi.yml
  format: yaml
  label: Offendersearch API Sources API
  slug: offendersearch-api-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-sources-api-openapi.yml
- filename: offendersearch-api-support-api-openapi.yml
  format: yaml
  label: Offendersearch API Support API
  slug: offendersearch-api-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-support-api-openapi.yml
- filename: offendersearch-api-team-api-openapi.yml
  format: yaml
  label: Offendersearch API Team API
  slug: offendersearch-api-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-team-api-openapi.yml
- filename: offendersearch-api-usage-api-openapi.yml
  format: yaml
  label: Offendersearch API Usage API
  slug: offendersearch-api-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offendersearch-api/openapi/offendersearch-api-usage-api-openapi.yml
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
  domain: offendersearch.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 08:41:40 2027 GMT
  host: www.offendersearch.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 08:27:04 2027 GMT
  host: offendersearch.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 16:30:24 2027 GMT
  host: api.offendersearch.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Offendersearch API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Offendersearch API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Offendersearch API
provider_slug: offendersearch-api
slug: offendersearch-api-domain-security
source_filename: offendersearch-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.offendersearch.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:41:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: offendersearch.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:27:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.offendersearch.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:30:24 2027 GMT\n  hsts: null\ndomains:\n- domain: offendersearch.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/offendersearch-api/security/offendersearch-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Background Checks
- Identity Verification
- Public Records
- Criminal Records
- Compliance
- Trust and Safety
- Human Resources
- Recruiting
- PropTech
- Tenant Screening
- Healthcare Screening
- Data API
- MCP Server
- Agent-Native
---
