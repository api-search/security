---
api_specs:
- filename: modash-io-ai-search-api-openapi.yml
  format: yaml
  label: Modash AI Search API
  slug: modash-io-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-ai-search-api-openapi.yml
- filename: modash-io-collaborations-api-openapi.yml
  format: yaml
  label: Modash Collaborations API
  slug: modash-io-collaborations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-collaborations-api-openapi.yml
- filename: modash-io-email-search-api-openapi.yml
  format: yaml
  label: Modash Email Search API
  slug: modash-io-email-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-email-search-api-openapi.yml
- filename: modash-io-instagram-api-openapi.yml
  format: yaml
  label: Modash Instagram API
  slug: modash-io-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-instagram-api-openapi.yml
- filename: modash-io-instagram-raw-data-api-openapi.yml
  format: yaml
  label: Modash Instagram Raw Data API
  slug: modash-io-instagram-raw-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-instagram-raw-data-api-openapi.yml
- filename: modash-io-system-api-openapi.yml
  format: yaml
  label: Modash System API
  slug: modash-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-system-api-openapi.yml
- filename: modash-io-tiktok-api-openapi.yml
  format: yaml
  label: Modash Tik Tok API
  slug: modash-io-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-tiktok-api-openapi.yml
- filename: modash-io-tiktok-raw-data-api-openapi.yml
  format: yaml
  label: Modash TikTok Raw Data API
  slug: modash-io-tiktok-raw-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-tiktok-raw-data-api-openapi.yml
- filename: modash-io-user-account-api-openapi.yml
  format: yaml
  label: Modash User Account API
  slug: modash-io-user-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-user-account-api-openapi.yml
- filename: modash-io-youtube-api-openapi.yml
  format: yaml
  label: Modash YouTube API
  slug: modash-io-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-youtube-api-openapi.yml
- filename: modash-io-youtube-raw-data-api-openapi.yml
  format: yaml
  label: Modash YouTube Raw Data API
  slug: modash-io-youtube-raw-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modash-io/openapi/modash-io-youtube-raw-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: modash.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
  - openai
  - slack
hosts:
- cert_expires: Mar 13 21:53:56 2027 GMT
  host: modash.io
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
name: Modash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Modash, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Modash
provider_slug: modash-io
slug: modash-io-domain-security
source_filename: modash-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: modash.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 21:53:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: modash.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modash-io/security/modash-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Influencer Marketing
- Creators
- Social Media
- Marketing
- Analytics
- MCP
---
