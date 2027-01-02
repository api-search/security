---
api_specs:
- filename: glimpze-io-public-api-openapi.yml
  format: yaml
  label: Glimpze Public API
  slug: glimpze-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimpze-io/openapi/glimpze-io-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: glimpze.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 03:15:34 2027 GMT
  host: glimpze.io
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
name: Glimpze Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glimpze, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Glimpze
provider_slug: glimpze-io
slug: glimpze-io-domain-security
source_filename: glimpze-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glimpze.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 03:15:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: glimpze.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glimpze-io/security/glimpze-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Live Chat
- Video Chat
- Customer Service
- Conversational AI
- Sales Engagement
- Website Widgets
- MCP
---
