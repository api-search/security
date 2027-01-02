---
api_specs:
- filename: sp-global-auditors-api-openapi.yml
  format: yaml
  label: S&P Global LLM-Ready API (kFinance)
  slug: kensho-llm-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sp-global/openapi/sp-global-auditors-api-openapi.yml
- filename: sp-global-extractions-api-openapi.yml
  format: yaml
  label: Kensho Extract API
  slug: kensho-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sp-global/openapi/sp-global-extractions-api-openapi.yml
- filename: sp-global-annotations-async-api-openapi.yml
  format: yaml
  label: Kensho NERD API
  slug: kensho-nerd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sp-global/openapi/sp-global-annotations-async-api-openapi.yml
- filename: sp-global-transcription-api-openapi.yml
  format: yaml
  label: Kensho Scribe Batch API v2
  slug: kensho-scribe-batch-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sp-global/openapi/sp-global-transcription-api-openapi.yml
- filename: kensho-scribe-realtime-asyncapi.yml
  format: yaml
  label: Kensho Scribe Real Time API
  slug: kensho-scribe-realtime-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/sp-global/asyncapi/kensho-scribe-realtime-asyncapi.yml
- filename: sp-global-transcription-api-openapi.yml
  format: yaml
  label: Kensho Scribe Batch API v1
  slug: kensho-scribe-batch-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sp-global/openapi/sp-global-transcription-api-openapi.yml
- filename: sp-global-funding-rounds-api-openapi.yml
  format: yaml
  label: S&P Global Funding Rounds API
  slug: sp-global-funding-rounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sp-global/openapi/sp-global-funding-rounds-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spglobal.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - notion
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kensho.com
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
  - openai
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: developer.spglobal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: www.spglobal.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 23:59:59 2027 GMT
  host: docs.kensho.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: S&P Global Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for S&P Global, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: S&P Global
provider_slug: sp-global
slug: sp-global-domain-security
source_filename: sp-global-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.spglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.spglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: null\n- host: docs.kensho.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: spglobal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: kensho.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sp-global/security/sp-global-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Capital IQ
- Commodity Insights
- Credit Ratings
- Document Extraction
- ESG
- Financial Data
- Index Data
- LLM
- MCP
- Market Intelligence
- Mobility
- Named Entity Recognition
- Speech-to-Text
- Real-Time
---
