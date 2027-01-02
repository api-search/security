---
api_specs:
- filename: dbt-se-agents-api-openapi.yml
  format: yaml
  label: DBT Capital Agents API
  slug: dbt-se-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-agents-api-openapi.yml
- filename: dbt-se-banking-api-openapi.yml
  format: yaml
  label: DBT Capital Banking API
  slug: dbt-se-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-banking-api-openapi.yml
- filename: dbt-se-bookkeeping-api-openapi.yml
  format: yaml
  label: DBT Capital Bookkeeping API
  slug: dbt-se-bookkeeping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-bookkeeping-api-openapi.yml
- filename: dbt-se-documents-api-openapi.yml
  format: yaml
  label: DBT Capital Documents API
  slug: dbt-se-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-documents-api-openapi.yml
- filename: dbt-se-files-api-openapi.yml
  format: yaml
  label: DBT Capital Files API
  slug: dbt-se-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-files-api-openapi.yml
- filename: dbt-se-identity-api-openapi.yml
  format: yaml
  label: DBT Capital Identity API
  slug: dbt-se-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-identity-api-openapi.yml
- filename: dbt-se-llm-api-openapi.yml
  format: yaml
  label: DBT Capital LLM API
  slug: dbt-se-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-llm-api-openapi.yml
- filename: dbt-se-notification-api-openapi.yml
  format: yaml
  label: DBT Capital Notification API
  slug: dbt-se-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-notification-api-openapi.yml
- filename: dbt-se-portfolio-api-openapi.yml
  format: yaml
  label: DBT Capital Portfolio API
  slug: dbt-se-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-portfolio-api-openapi.yml
- filename: dbt-se-prospect-api-openapi.yml
  format: yaml
  label: DBT Capital Prospect API
  slug: dbt-se-prospect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-prospect-api-openapi.yml
- filename: dbt-se-regulatory-records-api-openapi.yml
  format: yaml
  label: DBT Capital Regulatory Records API
  slug: dbt-se-regulatory-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-regulatory-records-api-openapi.yml
- filename: dbt-se-uc-api-openapi.yml
  format: yaml
  label: DBT Capital UC API
  slug: dbt-se-uc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-uc-api-openapi.yml
- filename: dbt-se-upload-api-openapi.yml
  format: yaml
  label: DBT Capital Upload API
  slug: dbt-se-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-upload-api-openapi.yml
- filename: dbt-se-workbooks-api-openapi.yml
  format: yaml
  label: DBT Capital Workbooks API
  slug: dbt-se-workbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dbt-se/openapi/dbt-se-workbooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dbt.se
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: dbt.se
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.p.dbt.se
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DBT Capital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DBT Capital, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DBT Capital
provider_slug: dbt-se
slug: dbt-se-domain-security
source_filename: dbt-se-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dbt.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.p.dbt.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dbt.se\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dbt-se/security/dbt-se-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Loans
- Sweden
- Business
---
