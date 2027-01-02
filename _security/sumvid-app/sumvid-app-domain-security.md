---
api_specs:
- filename: sumvid-app-account-api-openapi.yml
  format: yaml
  label: Sumvid Account API
  slug: sumvid-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-account-api-openapi.yml
- filename: sumvid-app-admin-api-openapi.yml
  format: yaml
  label: Sumvid Admin API
  slug: sumvid-app-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-admin-api-openapi.yml
- filename: sumvid-app-agent-api-openapi.yml
  format: yaml
  label: Sumvid Agent API
  slug: sumvid-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-agent-api-openapi.yml
- filename: sumvid-app-billing-api-openapi.yml
  format: yaml
  label: Sumvid Billing API
  slug: sumvid-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-billing-api-openapi.yml
- filename: sumvid-app-email-api-openapi.yml
  format: yaml
  label: Sumvid Email API
  slug: sumvid-app-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-email-api-openapi.yml
- filename: sumvid-app-events-api-openapi.yml
  format: yaml
  label: Sumvid Events API
  slug: sumvid-app-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-events-api-openapi.yml
- filename: sumvid-app-feedback-api-openapi.yml
  format: yaml
  label: Sumvid Feedback API
  slug: sumvid-app-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-feedback-api-openapi.yml
- filename: sumvid-app-health-api-openapi.yml
  format: yaml
  label: Sumvid Health API
  slug: sumvid-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-health-api-openapi.yml
- filename: sumvid-app-jobs-api-openapi.yml
  format: yaml
  label: Sumvid Jobs API
  slug: sumvid-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-jobs-api-openapi.yml
- filename: sumvid-app-public-videos-api-openapi.yml
  format: yaml
  label: Sumvid Public Videos API
  slug: sumvid-app-public-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-public-videos-api-openapi.yml
- filename: sumvid-app-queue-api-openapi.yml
  format: yaml
  label: Sumvid Queue API
  slug: sumvid-app-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-queue-api-openapi.yml
- filename: sumvid-app-statistics-api-openapi.yml
  format: yaml
  label: Sumvid Statistics API
  slug: sumvid-app-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-statistics-api-openapi.yml
- filename: sumvid-app-summarize-api-openapi.yml
  format: yaml
  label: Sumvid Summarize API
  slug: sumvid-app-summarize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-summarize-api-openapi.yml
- filename: sumvid-app-trial-api-openapi.yml
  format: yaml
  label: Sumvid Trial API
  slug: sumvid-app-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-trial-api-openapi.yml
- filename: sumvid-app-videos-api-openapi.yml
  format: yaml
  label: Sumvid Videos API
  slug: sumvid-app-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-videos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: sumvid.app
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 11:21:04 2027 GMT
  host: sumvid.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 13 01:46:06 2027 GMT
  host: api.sumvid.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sumvid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sumvid, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sumvid
provider_slug: sumvid-app
slug: sumvid-app-domain-security
source_filename: sumvid-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sumvid.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:21:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sumvid.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 01:46:06 2027 GMT\n  hsts: null\ndomains:\n- domain: sumvid.app\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sumvid-app/security/sumvid-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video Summarization
- Multilingual
- Software-as-a-Service
- Productivity
---
