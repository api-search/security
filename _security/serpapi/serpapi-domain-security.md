---
api_specs:
- filename: serpapi-account-api-openapi.yml
  format: yaml
  label: SerpApi Account API
  slug: serpapi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpapi/openapi/serpapi-account-api-openapi.yml
- filename: serpapi-search-api-openapi.yml
  format: yaml
  label: SerpApi Search API
  slug: serpapi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpapi/openapi/serpapi-search-api-openapi.yml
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
  domain: serpapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - postman
hosts:
- cert_expires: Feb 26 17:37:58 2027 GMT
  host: serpapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SerpApi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SerpApi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SerpApi
provider_slug: serpapi
slug: serpapi-domain-security
source_filename: serpapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serpapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 17:37:58 2027 GMT\n  hsts: false\ndomains:\n- domain: serpapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serpapi/security/serpapi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Bing
- Google
- Search
- Search Engines
- SERP
- Web Scraping
- AI Agents
- MCP
- Markdown
- Baidu
- DuckDuckGo
- YouTube
- Amazon
---
