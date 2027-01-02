---
api_specs:
- filename: zoho-analytics-bulk-export-asynchronous-api-openapi.yml
  format: yaml
  label: Zoho Analytics Bulk Export - Asynchronous API
  slug: zoho-analytics-bulk-export-asynchronous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-bulk-export-asynchronous-api-openapi.yml
- filename: zoho-analytics-bulk-export-synchronous-api-openapi.yml
  format: yaml
  label: Zoho Analytics Bulk Export - Synchronous API
  slug: zoho-analytics-bulk-export-synchronous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-bulk-export-synchronous-api-openapi.yml
- filename: zoho-analytics-bulk-import-asynchronous-api-openapi.yml
  format: yaml
  label: Zoho Analytics Bulk Import - Asynchronous API
  slug: zoho-analytics-bulk-import-asynchronous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-bulk-import-asynchronous-api-openapi.yml
- filename: zoho-analytics-bulk-import-batch-api-openapi.yml
  format: yaml
  label: Zoho Analytics Bulk Import - Batch API
  slug: zoho-analytics-bulk-import-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-bulk-import-batch-api-openapi.yml
- filename: zoho-analytics-bulk-import-synchronous-api-openapi.yml
  format: yaml
  label: Zoho Analytics Bulk Import - Synchronous API
  slug: zoho-analytics-bulk-import-synchronous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-bulk-import-synchronous-api-openapi.yml
- filename: zoho-analytics-data-apis-api-openapi.yml
  format: yaml
  label: Zoho Analytics Data APIs API
  slug: zoho-analytics-data-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-data-apis-api-openapi.yml
- filename: zoho-analytics-embed-apis-api-openapi.yml
  format: yaml
  label: Zoho Analytics Embed APIs API
  slug: zoho-analytics-embed-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-embed-apis-api-openapi.yml
- filename: zoho-analytics-metadata-apis-api-openapi.yml
  format: yaml
  label: Zoho Analytics Metadata APIs API
  slug: zoho-analytics-metadata-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-metadata-apis-api-openapi.yml
- filename: zoho-analytics-modeling-apis-api-openapi.yml
  format: yaml
  label: Zoho Analytics Modeling APIs API
  slug: zoho-analytics-modeling-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-modeling-apis-api-openapi.yml
- filename: zoho-analytics-sharing-collaboration-apis-api-openapi.yml
  format: yaml
  label: Zoho Analytics Sharing & Collaboration APIs API
  slug: zoho-analytics-sharing-collaboration-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-sharing-collaboration-apis-api-openapi.yml
- filename: zoho-analytics-user-management-apis-api-openapi.yml
  format: yaml
  label: Zoho Analytics User Management APIs API
  slug: zoho-analytics-user-management-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-analytics/openapi/zoho-analytics-user-management-apis-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zoho.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - hubspot
  - openai
  - postman
  - zoom
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.zoho.com
  hsts: true
  hsts_max_age: 64072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: analyticsapi.zoho.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zoho Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoho Analytics, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zoho Analytics
provider_slug: zoho-analytics
slug: zoho-analytics-domain-security
source_filename: zoho-analytics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoho.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: analyticsapi.zoho.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zoho.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  - postman\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoho-analytics/security/zoho-analytics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Intelligence
- Analytics
- Dashboards
- Reports
- Data Import
- Data Export
- Workspace
- Visualization
- Data Visualization
---
