---
api_specs:
- filename: konbiniapi-instagram-api-openapi.yml
  format: yaml
  label: KonbiniAPI Instagram API
  slug: konbiniapi-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konbiniapi/openapi/konbiniapi-instagram-api-openapi.yml
- filename: konbiniapi-tiktok-api-openapi.yml
  format: yaml
  label: KonbiniAPI TikTok API
  slug: konbiniapi-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konbiniapi/openapi/konbiniapi-tiktok-api-openapi.yml
- filename: konbiniapi-x-api-openapi.yml
  format: yaml
  label: KonbiniAPI X API
  slug: konbiniapi-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konbiniapi/openapi/konbiniapi-x-api-openapi.yml
- filename: konbiniapi-reddit-api-openapi.yml
  format: yaml
  label: KonbiniAPI Reddit API
  slug: konbiniapi-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konbiniapi/openapi/konbiniapi-reddit-api-openapi.yml
- filename: konbiniapi-linked-in-api-openapi.yml
  format: yaml
  label: KonbiniAPI Linked In API
  slug: konbiniapi-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konbiniapi/openapi/konbiniapi-linked-in-api-openapi.yml
- filename: konbiniapi-youtube-api-openapi.yml
  format: yaml
  label: KonbiniAPI YouTube API
  slug: konbiniapi-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konbiniapi/openapi/konbiniapi-youtube-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: konbiniapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
  - postman
hosts:
- cert_expires: Feb 19 16:59:36 2027 GMT
  host: konbiniapi.com
  hsts: false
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
- cert_expires: Feb  6 11:39:20 2027 GMT
  host: docs.konbiniapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 14:42:30 2027 GMT
  host: api.konbiniapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: KonbiniAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KonbiniAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: KonbiniAPI
provider_slug: konbiniapi
slug: konbiniapi-domain-security
source_filename: konbiniapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: konbiniapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:59:36 2027 GMT\n  hsts: false\n- host: docs.konbiniapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:39:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.konbiniapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 14:42:30 2027 GMT\n  hsts: null\ndomains:\n- domain: konbiniapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/konbiniapi/security/konbiniapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Social Media
- Instagram
- TikTok
- X
- Reddit
- LinkedIn
- ActivityStreams 2.0
- Web Scraping
- Data Extraction
- Public Data
- Influencer Marketing
- Social Listening
- Creator Tools
- MCP
- Agent Skills
- Agents
- A2A
---
