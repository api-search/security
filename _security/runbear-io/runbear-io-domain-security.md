---
api_specs:
- filename: runbear-io-openapi-generated.yml
  format: yaml
  label: Runbear API
  slug: runbear-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runbear-io/openapi/_ae-authored/runbear-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: runbear.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - microsoft
  - stripe
  - zoom
hosts:
- cert_expires: Feb 16 05:12:42 2027 GMT
  host: runbear.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Runbear Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Runbear, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Runbear
provider_slug: runbear-io
slug: runbear-io-domain-security
source_filename: runbear-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runbear.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:12:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: runbear.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runbear-io/security/runbear-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI
- Collaboration
- Slack
- Microsoft Teams
- HubSpot
- No-code
---
