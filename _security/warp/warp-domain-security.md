---
api_specs:
- filename: warp-agent-api-openapi.yml
  format: yaml
  label: Warp Agent API
  slug: warp-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warp/openapi/warp-agent-api-openapi.yml
- filename: warp-harness-support-api-openapi.yml
  format: yaml
  label: Warp Harness Support API
  slug: warp-harness-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warp/openapi/warp-harness-support-api-openapi.yml
- filename: warp-schedules-api-openapi.yml
  format: yaml
  label: Warp Schedules API
  slug: warp-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warp/openapi/warp-schedules-api-openapi.yml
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
  domain: warp.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar 12 01:31:19 2027 GMT
  host: www.warp.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 19:19:45 2027 GMT
  host: docs.warp.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 03:18:14 2027 GMT
  host: app.warp.dev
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
name: Warp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Warp, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Warp
provider_slug: warp
slug: warp-domain-security
source_filename: warp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.warp.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 01:31:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.warp.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:19:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.warp.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:18:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: warp.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n  \
  \  published: false\n"
source_yaml_url: https://artifacts.apis.io/warp/security/warp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Developer Tools
- Terminal
- AI Agents
- Cloud Agents
- Agentic Development
---
