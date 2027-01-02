---
api_specs:
- filename: tikpump-video-actions-api-openapi.yml
  format: yaml
  label: TikPump Live Launch Feed Actions API
  slug: tikpump-video-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikpump-video/openapi/tikpump-video-actions-api-openapi.yml
- filename: tikpump-video-feed-api-openapi.yml
  format: yaml
  label: TikPump Live Launch Feed Feed API
  slug: tikpump-video-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikpump-video/openapi/tikpump-video-feed-api-openapi.yml
- filename: tikpump-video-health-api-openapi.yml
  format: yaml
  label: TikPump Live Launch Feed Health API
  slug: tikpump-video-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikpump-video/openapi/tikpump-video-health-api-openapi.yml
- filename: tikpump-video-x402-api-openapi.yml
  format: yaml
  label: TikPump Live Launch Feed X402 API
  slug: tikpump-video-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tikpump-video/openapi/tikpump-video-x402-api-openapi.yml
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
  domain: tikpump.video
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 02:05:38 2027 GMT
  host: tikpump.video
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TikPump Live Launch Feed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TikPump Live Launch Feed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TikPump Live Launch Feed
provider_slug: tikpump-video
slug: tikpump-video-domain-security
source_filename: tikpump-video-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tikpump.video\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:05:38 2027 GMT\n  hsts: null\ndomains:\n- domain: tikpump.video\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tikpump-video/security/tikpump-video-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Solana
- Cryptocurrency
- Video
- MCP
- x402
- A2A
- Blinks
- Trends
---
