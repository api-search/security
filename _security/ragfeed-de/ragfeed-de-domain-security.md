---
api_specs:
- filename: ragfeed-de-batch-api-openapi.yml
  format: yaml
  label: ragfeed-de Batch API
  slug: ragfeed-de-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-batch-api-openapi.yml
- filename: ragfeed-de-crawl-api-openapi.yml
  format: yaml
  label: ragfeed-de Crawl API
  slug: ragfeed-de-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-crawl-api-openapi.yml
- filename: ragfeed-de-extract-api-openapi.yml
  format: yaml
  label: ragfeed-de Extract API
  slug: ragfeed-de-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-extract-api-openapi.yml
- filename: ragfeed-de-map-api-openapi.yml
  format: yaml
  label: ragfeed-de Map API
  slug: ragfeed-de-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-map-api-openapi.yml
- filename: ragfeed-de-monitor-api-openapi.yml
  format: yaml
  label: ragfeed-de Monitor API
  slug: ragfeed-de-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-monitor-api-openapi.yml
- filename: ragfeed-de-parse-api-openapi.yml
  format: yaml
  label: ragfeed-de Parse API
  slug: ragfeed-de-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-parse-api-openapi.yml
- filename: ragfeed-de-scrape-api-openapi.yml
  format: yaml
  label: ragfeed-de Scrape API
  slug: ragfeed-de-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-scrape-api-openapi.yml
- filename: ragfeed-de-search-api-openapi.yml
  format: yaml
  label: ragfeed-de Search API
  slug: ragfeed-de-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-search-api-openapi.yml
- filename: ragfeed-de-team-api-openapi.yml
  format: yaml
  label: ragfeed-de Team API
  slug: ragfeed-de-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-team-api-openapi.yml
- filename: ragfeed-de-v1-legacy-api-openapi.yml
  format: yaml
  label: ragfeed-de v1 (legacy) API
  slug: ragfeed-de-v1-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-v1-legacy-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ragfeed.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 10:13:41 2027 GMT
  host: ragfeed.de
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 22 10:13:41 2027 GMT
  host: api.ragfeed.de
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ragfeed-de Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ragfeed-de, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ragfeed-de
provider_slug: ragfeed-de
slug: ragfeed-de-domain-security
source_filename: ragfeed-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ragfeed.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 10:13:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ragfeed.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 10:13:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ragfeed.de\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ragfeed-de/security/ragfeed-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web Scraping
- Ai Data
- EU Hosting
- Compliance
- Software-as-a-Service
---
