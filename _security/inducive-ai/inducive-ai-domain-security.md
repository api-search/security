---
api_specs:
- filename: inducive-ai-webreader-openapi.yml
  format: yaml
  label: WebReader API
  slug: webreader
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-webreader-openapi.yml
- filename: inducive-ai-feedline-openapi.yml
  format: yaml
  label: Feedline API
  slug: feedline
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-feedline-openapi.yml
- filename: inducive-ai-social-downloader-openapi.yml
  format: yaml
  label: Social Downloader API
  slug: social-downloader
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-social-downloader-openapi.yml
- filename: inducive-ai-pipfeed-openapi.yml
  format: yaml
  label: PipFeed API
  slug: pipfeed
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inducive-ai/openapi/inducive-ai-pipfeed-openapi.yml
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
  domain: inducive.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 15:03:13 2027 GMT
  host: inducive.ai
  hsts: true
  hsts_max_age: 86400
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
name: Inducive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inducive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Inducive
provider_slug: inducive-ai
slug: inducive-ai-domain-security
source_filename: inducive-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inducive.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 15:03:13 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: inducive.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inducive-ai/security/inducive-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Web Scraping
- Content Extraction
- Markdown
- RSS
- Social Media
- RAG
- AI Agents
---
