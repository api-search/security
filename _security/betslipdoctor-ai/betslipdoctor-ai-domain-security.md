---
api_specs:
- filename: betslipdoctor-ai-board-api-openapi.yml
  format: yaml
  label: BetSlip Doctor Board API
  slug: betslipdoctor-ai-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betslipdoctor-ai/openapi/betslipdoctor-ai-board-api-openapi.yml
- filename: betslipdoctor-ai-grade-api-openapi.yml
  format: yaml
  label: BetSlip Doctor Grade API
  slug: betslipdoctor-ai-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betslipdoctor-ai/openapi/betslipdoctor-ai-grade-api-openapi.yml
- filename: betslipdoctor-ai-history-api-openapi.yml
  format: yaml
  label: BetSlip Doctor History API
  slug: betslipdoctor-ai-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betslipdoctor-ai/openapi/betslipdoctor-ai-history-api-openapi.yml
- filename: betslipdoctor-ai-reports-api-openapi.yml
  format: yaml
  label: BetSlip Doctor Reports API
  slug: betslipdoctor-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betslipdoctor-ai/openapi/betslipdoctor-ai-reports-api-openapi.yml
- filename: betslipdoctor-ai-slips-api-openapi.yml
  format: yaml
  label: BetSlip Doctor Slips API
  slug: betslipdoctor-ai-slips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/betslipdoctor-ai/openapi/betslipdoctor-ai-slips-api-openapi.yml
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
  domain: betslipdoctor.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 09:06:54 2027 GMT
  host: betslipdoctor.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 14:25:24 2027 GMT
  host: api.betslipdoctor.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BetSlip Doctor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BetSlip Doctor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BetSlip Doctor
provider_slug: betslipdoctor-ai
slug: betslipdoctor-ai-domain-security
source_filename: betslipdoctor-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: betslipdoctor.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 09:06:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.betslipdoctor.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 14:25:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: betslipdoctor.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/betslipdoctor-ai/security/betslipdoctor-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports
- Betting
- Analytics
- Mobile
---
