---
api_specs:
- filename: murmle-io-public-api-api-openapi.yml
  format: yaml
  label: Murmle public API
  slug: murmle-io-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murmle-io/openapi/murmle-io-public-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: murmle.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May 22 23:59:59 2027 GMT
  host: murmle.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Murmle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Murmle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Murmle
provider_slug: murmle-io
slug: murmle-io-domain-security
source_filename: murmle-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: murmle.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: murmle.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/murmle-io/security/murmle-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Audience Engagement
- Live Polling
- Quizzes
- Surveys
- Q&A
- Events
- Education
- MCP
---
