---
api_specs:
- filename: standard-metrics-budgets-api-openapi.yml
  format: yaml
  label: Standard Metrics Budgets API
  slug: standard-metrics-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-budgets-api-openapi.yml
- filename: standard-metrics-cap-table-api-openapi.yml
  format: yaml
  label: Standard Metrics Cap Table API
  slug: standard-metrics-cap-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-cap-table-api-openapi.yml
- filename: standard-metrics-companies-api-openapi.yml
  format: yaml
  label: Standard Metrics Companies API
  slug: standard-metrics-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-companies-api-openapi.yml
- filename: standard-metrics-custom-columns-api-openapi.yml
  format: yaml
  label: Standard Metrics Custom Columns API
  slug: standard-metrics-custom-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-custom-columns-api-openapi.yml
- filename: standard-metrics-documents-api-openapi.yml
  format: yaml
  label: Standard Metrics Documents API
  slug: standard-metrics-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-documents-api-openapi.yml
- filename: standard-metrics-firm-details-api-openapi.yml
  format: yaml
  label: Standard Metrics Firm Details API
  slug: standard-metrics-firm-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-firm-details-api-openapi.yml
- filename: standard-metrics-funds-api-openapi.yml
  format: yaml
  label: Standard Metrics Funds API
  slug: standard-metrics-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-funds-api-openapi.yml
- filename: standard-metrics-information-reports-api-openapi.yml
  format: yaml
  label: Standard Metrics Information Reports API
  slug: standard-metrics-information-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-information-reports-api-openapi.yml
- filename: standard-metrics-information-requests-api-openapi.yml
  format: yaml
  label: Standard Metrics Information Requests API
  slug: standard-metrics-information-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-information-requests-api-openapi.yml
- filename: standard-metrics-metrics-api-openapi.yml
  format: yaml
  label: Standard Metrics API
  slug: standard-metrics-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-metrics-api-openapi.yml
- filename: standard-metrics-notes-api-openapi.yml
  format: yaml
  label: Standard Metrics Notes API
  slug: standard-metrics-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-notes-api-openapi.yml
- filename: standard-metrics-o-api-openapi.yml
  format: yaml
  label: Standard Metrics O API
  slug: standard-metrics-o-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-o-api-openapi.yml
- filename: standard-metrics-users-api-openapi.yml
  format: yaml
  label: Standard Metrics Users API
  slug: standard-metrics-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-users-api-openapi.yml
- filename: standard-metrics-whoami-api-openapi.yml
  format: yaml
  label: Standard Metrics Whoami API
  slug: standard-metrics-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/standard-metrics/openapi/standard-metrics-whoami-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "amazon.com"
  - 0 issue "cloudflare.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: standardmetrics.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - dropbox
  - google
  - microsoft
hosts:
- cert_expires: Jan 23 20:55:34 2027 GMT
  host: standardmetrics.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 08:00:31 2027 GMT
  host: docs.standardmetrics.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 14:17:01 2027 GMT
  host: api.standardmetrics.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Standard Metrics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Standard Metrics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Standard Metrics
provider_slug: standard-metrics
slug: standard-metrics-domain-security
source_filename: standard-metrics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: standardmetrics.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 20:55:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.standardmetrics.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 08:00:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.standardmetrics.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 14:17:01 2027 GMT\n  hsts: null\ndomains:\n- domain: standardmetrics.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"cloudflare.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/standard-metrics/security/standard-metrics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Venture Capital
- Private Equity
- Portfolio Management
- Financial Data
- Investment Data
- Cap Table
- Metrics
- Reporting
- MCP
---
