---
api_specs:
- filename: answerthis-api-keys-api-openapi.yml
  format: yaml
  label: AnswerThis API keys API
  slug: answerthis-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-api-keys-api-openapi.yml
- filename: answerthis-papers-and-uploads-api-openapi.yml
  format: yaml
  label: AnswerThis Papers and uploads API
  slug: answerthis-papers-and-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-papers-and-uploads-api-openapi.yml
- filename: answerthis-research-refreshes-api-openapi.yml
  format: yaml
  label: AnswerThis Research refreshes API
  slug: answerthis-research-refreshes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-research-refreshes-api-openapi.yml
- filename: answerthis-review-executions-api-openapi.yml
  format: yaml
  label: AnswerThis Review executions API
  slug: answerthis-review-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-review-executions-api-openapi.yml
- filename: answerthis-reviews-api-openapi.yml
  format: yaml
  label: AnswerThis Reviews API
  slug: answerthis-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-reviews-api-openapi.yml
- filename: answerthis-screening-and-extraction-jobs-api-openapi.yml
  format: yaml
  label: AnswerThis Screening and extraction jobs API
  slug: answerthis-screening-and-extraction-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-screening-and-extraction-jobs-api-openapi.yml
- filename: answerthis-screening-decisions-and-snapshots-api-openapi.yml
  format: yaml
  label: AnswerThis Screening decisions and snapshots API
  slug: answerthis-screening-decisions-and-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-screening-decisions-and-snapshots-api-openapi.yml
- filename: answerthis-usage-api-openapi.yml
  format: yaml
  label: AnswerThis Usage API
  slug: answerthis-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/answerthis/openapi/answerthis-usage-api-openapi.yml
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
  domain: answerthis.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 04:04:00 2027 GMT
  host: answerthis.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 03:41:55 2027 GMT
  host: api.answerthis.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 04:03:44 2027 GMT
  host: app.answerthis.io
  hsts: false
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AnswerThis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AnswerThis, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AnswerThis
provider_slug: answerthis
slug: answerthis-domain-security
source_filename: answerthis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: answerthis.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:04:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.answerthis.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:41:55 2027 GMT\n  hsts: null\n- host: app.answerthis.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:03:44 2027 GMT\n  hsts: false\ndomains:\n- domain: answerthis.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/answerthis/security/answerthis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Research
- Academic Research
- Artificial Intelligence
- Literature Review
- Systematic Review
- Citations
- MCP
---
