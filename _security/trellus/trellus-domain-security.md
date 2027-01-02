---
api_specs:
- filename: trellus-bootstrap-api-openapi.yml
  format: yaml
  label: Trellus Bootstrap API
  slug: trellus-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-bootstrap-api-openapi.yml
- filename: trellus-get-audio-links-api-openapi.yml
  format: yaml
  label: Trellus Get Audio Links API
  slug: trellus-get-audio-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-get-audio-links-api-openapi.yml
- filename: trellus-metric-details-v7-api-openapi.yml
  format: yaml
  label: Trellus Metric Details V7 API
  slug: trellus-metric-details-v7-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-metric-details-v7-api-openapi.yml
- filename: trellus-session-api-openapi.yml
  format: yaml
  label: Trellus Session API
  slug: trellus-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-session-api-openapi.yml
- filename: trellus-session-list-v6-api-openapi.yml
  format: yaml
  label: Trellus Session List V6 API
  slug: trellus-session-list-v6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-session-list-v6-api-openapi.yml
- filename: trellus-visible-api-openapi.yml
  format: yaml
  label: Trellus Visible API
  slug: trellus-visible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-visible-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trellus.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  4 23:59:59 2027 GMT
  host: www.trellus.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trellus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trellus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Trellus
provider_slug: trellus
slug: trellus-domain-security
source_filename: trellus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trellus.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trellus.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trellus/security/trellus-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Sales
- Sales Dialer
- Telephony
- Call Analytics
- Conversation Intelligence
- AI Coaching
- MCP
- Webhook
- SDK
---
