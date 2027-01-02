---
api_specs:
- filename: revefi-create-a-custom-data-quality-monitor-api-openapi.yml
  format: yaml
  label: Revefi Create a Custom Data Quality Monitor API
  slug: revefi-create-a-custom-data-quality-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revefi/openapi/revefi-create-a-custom-data-quality-monitor-api-openapi.yml
- filename: revefi-delete-an-existing-custom-data-quality-monitor-api-openapi.yml
  format: yaml
  label: Revefi Delete an existing Custom Data Quality Monitor API
  slug: revefi-delete-an-existing-custom-data-quality-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revefi/openapi/revefi-delete-an-existing-custom-data-quality-monitor-api-openapi.yml
- filename: revefi-get-custom-data-quality-monitors-api-openapi.yml
  format: yaml
  label: Revefi Get Custom Data Quality Monitors API
  slug: revefi-get-custom-data-quality-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revefi/openapi/revefi-get-custom-data-quality-monitors-api-openapi.yml
- filename: revefi-get-custom-data-quality-monitors-by-artifact-api-openapi.yml
  format: yaml
  label: Revefi Get Custom Data Quality Monitors by Artifact API
  slug: revefi-get-custom-data-quality-monitors-by-artifact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revefi/openapi/revefi-get-custom-data-quality-monitors-by-artifact-api-openapi.yml
- filename: revefi-run-monitors-api-openapi.yml
  format: yaml
  label: Revefi Run Monitors API
  slug: revefi-run-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revefi/openapi/revefi-run-monitors-api-openapi.yml
- filename: revefi-update-an-existing-custom-data-quality-monitor-api-openapi.yml
  format: yaml
  label: Revefi Update an existing Custom Data Quality Monitor API
  slug: revefi-update-an-existing-custom-data-quality-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revefi/openapi/revefi-update-an-existing-custom-data-quality-monitor-api-openapi.yml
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
  domain: revefi.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 10 01:52:51 2027 GMT
  host: revefi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 18:08:24 2027 GMT
  host: docs.revefi.com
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
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: gateway.revefi.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Revefi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revefi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Revefi
provider_slug: revefi
slug: revefi-domain-security
source_filename: revefi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: revefi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 01:52:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.revefi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 18:08:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gateway.revefi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: revefi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revefi/security/revefi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Data Quality
- Data Observability
- FinOps
- Cost Optimization
- Analytics
- Snowflake
- Databricks
- BigQuery
- Artificial Intelligence
- MCP
---
