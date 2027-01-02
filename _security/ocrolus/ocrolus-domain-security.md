---
api_specs:
- filename: ocrolus-book-commands-api-openapi.yml
  format: yaml
  label: Ocrolus Book Commands API
  slug: ocrolus-book-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-book-commands-api-openapi.yml
- filename: ocrolus-book-queries-api-openapi.yml
  format: yaml
  label: Ocrolus Book Queries API
  slug: ocrolus-book-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-book-queries-api-openapi.yml
- filename: ocrolus-business-history-api-openapi.yml
  format: yaml
  label: Ocrolus Business history API
  slug: ocrolus-business-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-business-history-api-openapi.yml
- filename: ocrolus-business-verification-deprecated-api-openapi.yml
  format: yaml
  label: Ocrolus Business Verification (Deprecated) API
  slug: ocrolus-business-verification-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-business-verification-deprecated-api-openapi.yml
- filename: ocrolus-capture-api-openapi.yml
  format: yaml
  label: Ocrolus Capture API
  slug: ocrolus-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-capture-api-openapi.yml
- filename: ocrolus-cash-flow-analytics-api-openapi.yml
  format: yaml
  label: Ocrolus Cash Flow Analytics API
  slug: ocrolus-cash-flow-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-cash-flow-analytics-api-openapi.yml
- filename: ocrolus-detect-api-openapi.yml
  format: yaml
  label: Ocrolus Detect API
  slug: ocrolus-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-detect-api-openapi.yml
- filename: ocrolus-encore-api-openapi.yml
  format: yaml
  label: Ocrolus Encore API
  slug: ocrolus-encore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-encore-api-openapi.yml
- filename: ocrolus-file-uploads-api-openapi.yml
  format: yaml
  label: Ocrolus File Uploads API
  slug: ocrolus-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-file-uploads-api-openapi.yml
- filename: ocrolus-income-api-openapi.yml
  format: yaml
  label: Ocrolus Income API
  slug: ocrolus-income-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-income-api-openapi.yml
- filename: ocrolus-legacy-cash-flow-analytics-deprecated-api-openapi.yml
  format: yaml
  label: Ocrolus Legacy Cash Flow Analytics (Deprecated) API
  slug: ocrolus-legacy-cash-flow-analytics-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-legacy-cash-flow-analytics-deprecated-api-openapi.yml
- filename: ocrolus-org-level-webhooks-api-openapi.yml
  format: yaml
  label: Ocrolus Org Level Webhooks API
  slug: ocrolus-org-level-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-org-level-webhooks-api-openapi.yml
- filename: ocrolus-tag-management-api-openapi.yml
  format: yaml
  label: Ocrolus Tag Management API
  slug: ocrolus-tag-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-tag-management-api-openapi.yml
- filename: ocrolus-user-management-api-openapi.yml
  format: yaml
  label: Ocrolus User management API
  slug: ocrolus-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-user-management-api-openapi.yml
- filename: ocrolus-webhooks-api-openapi.yml
  format: yaml
  label: Ocrolus Webhooks API
  slug: ocrolus-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-webhooks-api-openapi.yml
- filename: ocrolus-oauth-api-openapi.yml
  format: yaml
  label: Ocrolus OAUTH API
  slug: ocrolus-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocrolus/openapi/ocrolus-oauth-api-openapi.yml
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
  domain: ocrolus.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - slack
  - twilio
hosts:
- cert_expires: Jan 30 15:31:20 2027 GMT
  host: ocrolus.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 07:46:45 2027 GMT
  host: docs.ocrolus.com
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
- cert_expires: Mar 17 03:07:43 2027 GMT
  host: api.ocrolus.com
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
name: Ocrolus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ocrolus, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ocrolus
provider_slug: ocrolus
slug: ocrolus-domain-security
source_filename: ocrolus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ocrolus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:31:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ocrolus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 07:46:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ocrolus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 03:07:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ocrolus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  -\
  \ slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ocrolus/security/ocrolus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Document Automation
- Lending
- Underwriting
- OCR
- Fraud Prevention
- Income Verification
- Bank Statement Analysis
- Mortgage
- Machine Learning
- Cash Flow Analytics
---
