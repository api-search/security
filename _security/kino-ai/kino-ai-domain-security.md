---
api_specs:
- filename: kino-ai-bins-api-openapi.yml
  format: yaml
  label: Kino AI Bins API
  slug: kino-ai-bins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kino-ai/openapi/kino-ai-bins-api-openapi.yml
- filename: kino-ai-imports-api-openapi.yml
  format: yaml
  label: Kino AI Imports API
  slug: kino-ai-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kino-ai/openapi/kino-ai-imports-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kino.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - slack
hosts:
- cert_expires: Jan 25 05:43:07 2027 GMT
  host: kino.ai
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
name: Kino AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kino AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kino AI
provider_slug: kino-ai
slug: kino-ai-domain-security
source_filename: kino-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kino.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 05:43:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kino.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kino-ai/security/kino-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Video Editing
- Artificial Intelligence
- Media Management
- Collaboration
- AI Agents
- MCP
---
