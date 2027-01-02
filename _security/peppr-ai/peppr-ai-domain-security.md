---
api_specs:
- filename: peppr-ai-call-analysis-api-openapi.yml
  format: yaml
  label: Peppr Call Analysis API
  slug: peppr-ai-call-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-call-analysis-api-openapi.yml
- filename: peppr-ai-call-notes-api-openapi.yml
  format: yaml
  label: Peppr Call Notes API
  slug: peppr-ai-call-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-call-notes-api-openapi.yml
- filename: peppr-ai-dashboard-api-openapi.yml
  format: yaml
  label: Peppr Dashboard API
  slug: peppr-ai-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-dashboard-api-openapi.yml
- filename: peppr-ai-knowledge-base-api-openapi.yml
  format: yaml
  label: Peppr Knowledge Base API
  slug: peppr-ai-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-knowledge-base-api-openapi.yml
- filename: peppr-ai-qa-pairs-api-openapi.yml
  format: yaml
  label: Peppr QA Pairs API
  slug: peppr-ai-qa-pairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-qa-pairs-api-openapi.yml
- filename: peppr-ai-sessions-api-openapi.yml
  format: yaml
  label: Peppr Sessions API
  slug: peppr-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-sessions-api-openapi.yml
- filename: peppr-ai-system-api-openapi.yml
  format: yaml
  label: Peppr System API
  slug: peppr-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-system-api-openapi.yml
- filename: peppr-ai-transcripts-api-openapi.yml
  format: yaml
  label: Peppr Transcripts API
  slug: peppr-ai-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppr-ai/openapi/peppr-ai-transcripts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usepeppr.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 13:49:24 2027 GMT
  host: www.usepeppr.ai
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
name: Peppr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peppr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Peppr
provider_slug: peppr-ai
slug: peppr-ai-domain-security
source_filename: peppr-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usepeppr.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:49:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usepeppr.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peppr-ai/security/peppr-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Copilot
- Call Analytics
- Sales Enablement
- Conversation Intelligence
- Knowledge Management
- Sales Coaching
- Integration
---
