---
api_specs:
- filename: promptloop-batches-api-openapi.yml
  format: yaml
  label: PromptLoop Batches API
  slug: promptloop-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-batches-api-openapi.yml
- filename: promptloop-company-lists-api-openapi.yml
  format: yaml
  label: PromptLoop Company Lists API
  slug: promptloop-company-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-company-lists-api-openapi.yml
- filename: promptloop-tasks-api-openapi.yml
  format: yaml
  label: PromptLoop Tasks API
  slug: promptloop-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-tasks-api-openapi.yml
- filename: promptloop-team-api-openapi.yml
  format: yaml
  label: PromptLoop Team API
  slug: promptloop-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptloop/openapi/promptloop-team-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: promptloop.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 05:15:59 2027 GMT
  host: www.promptloop.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PromptLoop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PromptLoop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: PromptLoop
provider_slug: promptloop
slug: promptloop-domain-security
source_filename: promptloop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.promptloop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 05:15:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: promptloop.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/promptloop/security/promptloop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Data Enrichment
- Sales Intelligence
- Web Scraping
- Go-To-Market
- Batch Processing
- MCP
---
