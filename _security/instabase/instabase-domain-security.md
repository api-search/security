---
api_specs:
- filename: instabase-audit-api-openapi.yml
  format: yaml
  label: Instabase Audit API
  slug: instabase-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabase/openapi/instabase-audit-api-openapi.yml
- filename: instabase-batches-api-openapi.yml
  format: yaml
  label: Instabase Batches API
  slug: instabase-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabase/openapi/instabase-batches-api-openapi.yml
- filename: instabase-files-api-openapi.yml
  format: yaml
  label: Instabase Files API
  slug: instabase-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabase/openapi/instabase-files-api-openapi.yml
- filename: instabase-jobs-api-openapi.yml
  format: yaml
  label: Instabase Jobs API
  slug: instabase-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabase/openapi/instabase-jobs-api-openapi.yml
- filename: instabase-runs-api-openapi.yml
  format: yaml
  label: Instabase Runs API
  slug: instabase-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabase/openapi/instabase-runs-api-openapi.yml
- filename: instabase-secrets-api-openapi.yml
  format: yaml
  label: Instabase Secrets API
  slug: instabase-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabase/openapi/instabase-secrets-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: instabase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - slack
  - twilio
hosts:
- cert_expires: Feb  1 04:54:19 2027 GMT
  host: www.instabase.com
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
- cert_expires: Feb 14 18:31:35 2027 GMT
  host: docs.instabase.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: aihub.instabase.com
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
name: Instabase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Instabase, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Instabase
provider_slug: instabase
slug: instabase-domain-security
source_filename: instabase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.instabase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:54:19 2027 GMT\n  hsts: false\n- host: docs.instabase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:31:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: aihub.instabase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: instabase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  -\
  \ atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instabase/security/instabase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Intelligent Document Processing
- Document AI
- Artificial Intelligence
- Machine Learning
- Automation
- Data Extraction
- LLM
- Financial Services
- Insurance
---
