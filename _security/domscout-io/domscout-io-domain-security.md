---
api_specs:
- filename: domscout-io-account-api-openapi.yml
  format: yaml
  label: domscout Account API
  slug: domscout-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-account-api-openapi.yml
- filename: domscout-io-ai-api-openapi.yml
  format: yaml
  label: domscout AI API
  slug: domscout-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-ai-api-openapi.yml
- filename: domscout-io-batch-api-openapi.yml
  format: yaml
  label: domscout Batch API
  slug: domscout-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-batch-api-openapi.yml
- filename: domscout-io-capture-api-openapi.yml
  format: yaml
  label: domscout Capture API
  slug: domscout-io-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-capture-api-openapi.yml
- filename: domscout-io-crawl-api-openapi.yml
  format: yaml
  label: domscout Crawl API
  slug: domscout-io-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-crawl-api-openapi.yml
- filename: domscout-io-crawl-schedules-api-openapi.yml
  format: yaml
  label: domscout Crawl schedules API
  slug: domscout-io-crawl-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-crawl-schedules-api-openapi.yml
- filename: domscout-io-discovery-api-openapi.yml
  format: yaml
  label: domscout Discovery API
  slug: domscout-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-discovery-api-openapi.yml
- filename: domscout-io-feedback-api-openapi.yml
  format: yaml
  label: domscout Feedback API
  slug: domscout-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-feedback-api-openapi.yml
- filename: domscout-io-jobs-api-openapi.yml
  format: yaml
  label: domscout Jobs API
  slug: domscout-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-jobs-api-openapi.yml
- filename: domscout-io-monitors-api-openapi.yml
  format: yaml
  label: domscout Monitors API
  slug: domscout-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-monitors-api-openapi.yml
- filename: domscout-io-search-api-openapi.yml
  format: yaml
  label: domscout Search API
  slug: domscout-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-search-api-openapi.yml
- filename: domscout-io-semantic-index-api-openapi.yml
  format: yaml
  label: domscout Semantic Index API
  slug: domscout-io-semantic-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-semantic-index-api-openapi.yml
- filename: domscout-io-webhooks-api-openapi.yml
  format: yaml
  label: domscout Webhooks API
  slug: domscout-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-webhooks-api-openapi.yml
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
  domain: domscout.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 10:39:27 2027 GMT
  host: domscout.io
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
name: domscout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for domscout, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: domscout
provider_slug: domscout-io
slug: domscout-io-domain-security
source_filename: domscout-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: domscout.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 10:39:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: domscout.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/domscout-io/security/domscout-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Browser Automation
- Screenshots
- Web Scraping
- Markdown
- Crawling
- AI Agents
- MCP
- Web Monitoring
- Headless Chrome
---
