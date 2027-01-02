---
api_specs:
- filename: zenrows-universal-scraper-api-openapi.yml
  format: yaml
  label: ZenRows Universal Scraper API
  slug: zenrows-universal-scraper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-universal-scraper-api-openapi.yml
- filename: zenrows-account-api-openapi.yml
  format: yaml
  label: ZenRows Account API
  slug: zenrows-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-account-api-openapi.yml
- filename: zenrows-batch-api-openapi.yml
  format: yaml
  label: ZenRows Batch API
  slug: zenrows-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-batch-api-openapi.yml
- filename: zenrows-crawl-api-openapi.yml
  format: yaml
  label: ZenRows Crawl API
  slug: zenrows-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-crawl-api-openapi.yml
- filename: zenrows-extract-api-openapi.yml
  format: yaml
  label: ZenRows Extract API
  slug: zenrows-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-extract-api-openapi.yml
- filename: zenrows-fetch-api-openapi.yml
  format: yaml
  label: ZenRows Fetch API
  slug: zenrows-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-fetch-api-openapi.yml
- filename: zenrows-onboarding-api-openapi.yml
  format: yaml
  label: ZenRows Onboarding API
  slug: zenrows-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-onboarding-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      - h2
      - h3
      target: mcp.zenrows.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: zenrows.com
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
  - openai
hosts:
- cert_expires: Feb 24 11:30:58 2027 GMT
  host: www.zenrows.com
  hsts: null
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
- cert_expires: Jan 28 16:11:51 2027 GMT
  host: docs.zenrows.com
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
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: api.zenrows.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ZenRows Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZenRows, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ZenRows
provider_slug: zenrows
slug: zenrows-domain-security
source_filename: zenrows-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zenrows.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:30:58 2027 GMT\n  hsts: null\n- host: docs.zenrows.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:11:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.zenrows.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zenrows.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.zenrows.com\n      alpn:\n      - mcp\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/zenrows/security/zenrows-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web Scraping
- Data Extraction
- Anti-Bot
- Proxies
- Residential Proxies
- Browser Automation
- Screenshots
- CAPTCHA
- Artificial Intelligence
- MCP
- Spain
---
