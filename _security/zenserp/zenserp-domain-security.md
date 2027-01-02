---
api_specs:
- filename: zenserp-batch-api-openapi.yml
  format: yaml
  label: Zenserp Batch API
  slug: zenserp-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenserp/openapi/zenserp-batch-api-openapi.yml
- filename: zenserp-lists-api-openapi.yml
  format: yaml
  label: Zenserp Lists API
  slug: zenserp-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenserp/openapi/zenserp-lists-api-openapi.yml
- filename: zenserp-search-api-openapi.yml
  format: yaml
  label: Zenserp Search API
  slug: zenserp-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenserp/openapi/zenserp-search-api-openapi.yml
- filename: zenserp-shopping-api-openapi.yml
  format: yaml
  label: Zenserp Shopping Product Page API
  slug: zenserp-shopping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenserp/openapi/zenserp-shopping-api-openapi.yml
- filename: zenserp-trends-api-openapi.yml
  format: yaml
  label: Zenserp Trends API
  slug: zenserp-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenserp/openapi/zenserp-trends-api-openapi.yml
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
  domain: zenserp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 22:14:36 2027 GMT
  host: zenserp.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: app.zenserp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zenserp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zenserp, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zenserp
provider_slug: zenserp
slug: zenserp-domain-security
source_filename: zenserp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zenserp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:14:36 2027 GMT\n  hsts: false\n- host: app.zenserp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: zenserp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zenserp/security/zenserp-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SERP
- Search Engine Results
- Google Search
- Web Scraping
- SEO
- Image Search
- News Search
- Shopping Search
- Maps
- YouTube Search
- Bing
- Yandex
- DuckDuckGo
- Geolocation
- Keyword Research
---
