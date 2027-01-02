---
api_specs:
- filename: microsoft-excel-advanced-charts-api-openapi.yml
  format: yaml
  label: Microsoft Excel (Advanced) Charts API
  slug: microsoft-excel-advanced-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-excel-advanced/openapi/microsoft-excel-advanced-charts-api-openapi.yml
- filename: microsoft-excel-advanced-functions-api-openapi.yml
  format: yaml
  label: Microsoft Excel (Advanced) Functions API
  slug: microsoft-excel-advanced-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-excel-advanced/openapi/microsoft-excel-advanced-functions-api-openapi.yml
- filename: microsoft-excel-advanced-range-api-openapi.yml
  format: yaml
  label: Microsoft Excel (Advanced) Range API
  slug: microsoft-excel-advanced-range-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-excel-advanced/openapi/microsoft-excel-advanced-range-api-openapi.yml
- filename: microsoft-excel-advanced-sessions-api-openapi.yml
  format: yaml
  label: Microsoft Excel (Advanced) Sessions API
  slug: microsoft-excel-advanced-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-excel-advanced/openapi/microsoft-excel-advanced-sessions-api-openapi.yml
- filename: microsoft-excel-advanced-tables-api-openapi.yml
  format: yaml
  label: Microsoft Excel (Advanced) Tables API
  slug: microsoft-excel-advanced-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-excel-advanced/openapi/microsoft-excel-advanced-tables-api-openapi.yml
- filename: microsoft-excel-advanced-worksheets-api-openapi.yml
  format: yaml
  label: Microsoft Excel (Advanced) Worksheets API
  slug: microsoft-excel-advanced-worksheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-excel-advanced/openapi/microsoft-excel-advanced-worksheets-api-openapi.yml
- filename: microsoft-excel-advanced-named-items-api-openapi.yml
  format: yaml
  label: Microsoft Excel (Advanced) Named Items API
  slug: microsoft-excel-advanced-named-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-excel-advanced/openapi/microsoft-excel-advanced-named-items-api-openapi.yml
- filename: microsoft-excel-advanced-table-columns-api-openapi.yml
  format: yaml
  label: Microsoft Excel (Advanced) Table Columns API
  slug: microsoft-excel-advanced-table-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-excel-advanced/openapi/microsoft-excel-advanced-table-columns-api-openapi.yml
- filename: microsoft-excel-advanced-table-rows-api-openapi.yml
  format: yaml
  label: Microsoft Excel (Advanced) Table Rows API
  slug: microsoft-excel-advanced-table-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-excel-advanced/openapi/microsoft-excel-advanced-table-rows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 19:07:52 2027 GMT
  host: developer.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Excel (Advanced) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Excel (Advanced), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Excel (Advanced)
provider_slug: microsoft-excel-advanced
slug: microsoft-excel-advanced-domain-security
source_filename: microsoft-excel-advanced-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: developer.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 19:07:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-excel-advanced/security/microsoft-excel-advanced-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Business Intelligence
- Data Analysis
- Office
- Spreadsheets
---
