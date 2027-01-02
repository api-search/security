---
api_specs:
- filename: bright-data-access-api-openapi.yml
  format: yaml
  label: Bright Data Access API
  slug: bright-data-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-access-api-openapi.yml
- filename: bright-data-archive-api-openapi.yml
  format: yaml
  label: Bright Data Archive API
  slug: bright-data-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-archive-api-openapi.yml
- filename: bright-data-billing-api-openapi.yml
  format: yaml
  label: Bright Data Billing API
  slug: bright-data-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-billing-api-openapi.yml
- filename: bright-data-datasets-api-openapi.yml
  format: yaml
  label: Bright Data Datasets API
  slug: bright-data-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-datasets-api-openapi.yml
- filename: bright-data-lookup-api-openapi.yml
  format: yaml
  label: Bright Data Lookup API
  slug: bright-data-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-lookup-api-openapi.yml
- filename: bright-data-proxies-api-openapi.yml
  format: yaml
  label: Bright Data Proxies API
  slug: bright-data-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-proxies-api-openapi.yml
- filename: bright-data-scrape-api-openapi.yml
  format: yaml
  label: Bright Data Scrape API
  slug: bright-data-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-scrape-api-openapi.yml
- filename: bright-data-sessions-api-openapi.yml
  format: yaml
  label: Bright Data Sessions API
  slug: bright-data-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-sessions-api-openapi.yml
- filename: bright-data-shield-api-openapi.yml
  format: yaml
  label: Bright Data Shield API
  slug: bright-data-shield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-shield-api-openapi.yml
- filename: bright-data-tokens-api-openapi.yml
  format: yaml
  label: Bright Data Tokens API
  slug: bright-data-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-tokens-api-openapi.yml
- filename: bright-data-unlock-api-openapi.yml
  format: yaml
  label: Bright Data Unlock API
  slug: bright-data-unlock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-unlock-api-openapi.yml
- filename: bright-data-ips-api-openapi.yml
  format: yaml
  label: Bright Data I Ps API
  slug: bright-data-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-ips-api-openapi.yml
- filename: bright-data-scraping-browser-asyncapi.yml
  format: yaml
  label: Bright Data Scraping Browser (Browser API) CDP WebSocket
  slug: bright-data-scraping-browser-cdp
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/bright-data/asyncapi/bright-data-scraping-browser-asyncapi.yml
- filename: bright-data-delivery-api-openapi.yml
  format: yaml
  label: Bright Data Delivery API
  slug: bright-data-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-delivery-api-openapi.yml
- filename: bright-data-snapshots-api-openapi.yml
  format: yaml
  label: Bright Data Snapshots API
  slug: bright-data-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-snapshots-api-openapi.yml
- filename: bright-data-zones-api-openapi.yml
  format: yaml
  label: Bright Data Zones API
  slug: bright-data-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-data/openapi/bright-data-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brightdata.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - slack
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: superproxy.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 20:04:42 2027 GMT
  host: brightdata.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 31 02:19:44 2027 GMT
  host: docs.brightdata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: brd.superproxy.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bright Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bright Data, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bright Data
provider_slug: bright-data
slug: bright-data-domain-security
source_filename: bright-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brightdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:04:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.brightdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 02:19:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: brd.superproxy.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: brightdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: superproxy.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bright-data/security/bright-data-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web Data
- Web Scraping
- Proxy
- Residential Proxy
- Datacenter Proxy
- ISP Proxy
- Mobile Proxy
- SERP
- Web Unlocker
- Scraping Browser
- Dataset Marketplace
- MCP
- AI Agents
- Data Extraction
---
