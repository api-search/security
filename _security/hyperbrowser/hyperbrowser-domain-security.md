---
api_specs:
- filename: hyperbrowser-sessions-api-openapi.yml
  format: yaml
  label: Hyperbrowser Sessions API
  slug: sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-sessions-api-openapi.yml
- filename: hyperbrowser-profiles-api-openapi.yml
  format: yaml
  label: Hyperbrowser Profiles API
  slug: profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-profiles-api-openapi.yml
- filename: hyperbrowser-scrape-api-openapi.yml
  format: yaml
  label: Hyperbrowser Scrape API
  slug: scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-scrape-api-openapi.yml
- filename: hyperbrowser-crawl-api-openapi.yml
  format: yaml
  label: Hyperbrowser Crawl API
  slug: crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-crawl-api-openapi.yml
- filename: hyperbrowser-extract-api-openapi.yml
  format: yaml
  label: Hyperbrowser Extract API
  slug: extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-extract-api-openapi.yml
- filename: hyperbrowser-extensions-api-openapi.yml
  format: yaml
  label: Hyperbrowser Extensions API
  slug: extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-extensions-api-openapi.yml
- filename: hyperbrowser-web-api-openapi.yml
  format: yaml
  label: Hyperbrowser Web API
  slug: web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-web-api-openapi.yml
- filename: hyperbrowser-profile-api-openapi.yml
  format: yaml
  label: Hyperbrowser Profile API
  slug: hyperbrowser-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-profile-api-openapi.yml
- filename: hyperbrowser-session-api-openapi.yml
  format: yaml
  label: Hyperbrowser Session API
  slug: hyperbrowser-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-session-api-openapi.yml
- filename: hyperbrowser-task-api-openapi.yml
  format: yaml
  label: Hyperbrowser Task API
  slug: hyperbrowser-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-task-api-openapi.yml
- filename: hyperbrowser-x402-api-openapi.yml
  format: yaml
  label: Hyperbrowser X402 API
  slug: hyperbrowser-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-x402-api-openapi.yml
- filename: hyperbrowser-images-api-openapi.yml
  format: yaml
  label: Hyperbrowser Images API
  slug: hyperbrowser-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-images-api-openapi.yml
- filename: hyperbrowser-sandboxes-api-openapi.yml
  format: yaml
  label: Hyperbrowser Sandboxes API
  slug: hyperbrowser-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-sandboxes-api-openapi.yml
- filename: hyperbrowser-secrets-api-openapi.yml
  format: yaml
  label: Hyperbrowser Secrets API
  slug: hyperbrowser-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-secrets-api-openapi.yml
- filename: hyperbrowser-snapshots-api-openapi.yml
  format: yaml
  label: Hyperbrowser Snapshots API
  slug: hyperbrowser-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-snapshots-api-openapi.yml
- filename: hyperbrowser-vaults-api-openapi.yml
  format: yaml
  label: Hyperbrowser Vaults API
  slug: hyperbrowser-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-vaults-api-openapi.yml
- filename: hyperbrowser-volumes-api-openapi.yml
  format: yaml
  label: Hyperbrowser Volumes API
  slug: hyperbrowser-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperbrowser/openapi/hyperbrowser-volumes-api-openapi.yml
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
  domain: hyperbrowser.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar 10 07:20:56 2027 GMT
  host: hyperbrowser.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 12:36:20 2027 GMT
  host: docs.hyperbrowser.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 09:48:39 2027 GMT
  host: api.hyperbrowser.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hyperbrowser Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hyperbrowser, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hyperbrowser
provider_slug: hyperbrowser
slug: hyperbrowser-domain-security
source_filename: hyperbrowser-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hyperbrowser.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 07:20:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.hyperbrowser.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 12:36:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hyperbrowser.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 09:48:39 2027 GMT\n  hsts: null\ndomains:\n- domain: hyperbrowser.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperbrowser/security/hyperbrowser-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Browser Automation
- Browser Infrastructure
- Web Scraping
- Web Crawling
- Data Extraction
- AI Agents
- Computer Use
- Stealth
- Proxies
- CAPTCHA Solving
- MCP
- Hyper Agent
- x402
---
