---
api_specs:
- filename: trygravity-ai-ads-api-openapi.yml
  format: yaml
  label: Gravity Ads API
  slug: trygravity-ai-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trygravity-ai/openapi/trygravity-ai-ads-api-openapi.yml
- filename: trygravity-ai-health-api-openapi.yml
  format: yaml
  label: Gravity Health API
  slug: trygravity-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trygravity-ai/openapi/trygravity-ai-health-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trygravity.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 28 04:24:25 2027 GMT
  host: trygravity.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gravity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gravity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gravity
provider_slug: trygravity-ai
slug: trygravity-ai-domain-security
source_filename: trygravity-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trygravity.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 04:24:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trygravity.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trygravity-ai/security/trygravity-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- Ad Network
- Artificial Intelligence
- Contextual Advertising
- Conversational AI
- Monetization
- MCP
- Agents
---
