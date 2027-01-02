---
api_specs:
- filename: fintary-agents-api-openapi.yml
  format: yaml
  label: Fintary Agents API
  slug: fintary-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-agents-api-openapi.yml
- filename: fintary-ams-agents-api-openapi.yml
  format: yaml
  label: Fintary AMS - Agents API
  slug: fintary-ams-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-agents-api-openapi.yml
- filename: fintary-ams-configs-api-openapi.yml
  format: yaml
  label: Fintary AMS - Configs API
  slug: fintary-ams-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-configs-api-openapi.yml
- filename: fintary-ams-customers-api-openapi.yml
  format: yaml
  label: Fintary AMS - Customers API
  slug: fintary-ams-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-customers-api-openapi.yml
- filename: fintary-ams-policies-api-openapi.yml
  format: yaml
  label: Fintary AMS - Policies API
  slug: fintary-ams-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-policies-api-openapi.yml
- filename: fintary-ams-registry-api-openapi.yml
  format: yaml
  label: Fintary AMS - Registry API
  slug: fintary-ams-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-registry-api-openapi.yml
- filename: fintary-ams-tasks-api-openapi.yml
  format: yaml
  label: Fintary AMS - Tasks API
  slug: fintary-ams-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-tasks-api-openapi.yml
- filename: fintary-analytics-api-openapi.yml
  format: yaml
  label: Fintary Analytics API
  slug: fintary-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-analytics-api-openapi.yml
- filename: fintary-commission-reports-api-openapi.yml
  format: yaml
  label: Fintary Commission Reports API
  slug: fintary-commission-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-commission-reports-api-openapi.yml
- filename: fintary-documents-api-openapi.yml
  format: yaml
  label: Fintary Documents API
  slug: fintary-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-documents-api-openapi.yml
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
  domain: fintary.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Feb 10 06:27:49 2027 GMT
  host: fintary.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 09:33:47 2027 GMT
  host: api.fintary.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fintary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fintary, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fintary
provider_slug: fintary
slug: fintary-domain-security
source_filename: fintary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fintary.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 06:27:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fintary.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:33:47 2027 GMT\n  hsts: null\ndomains:\n- domain: fintary.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fintary/security/fintary-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Insurance
- Insurtech
- Commissions
- Revenue Operations
- Analytics
- Agency Management
- Policy Management
- Payouts
- Reconciliation
- OpenAPI
---
