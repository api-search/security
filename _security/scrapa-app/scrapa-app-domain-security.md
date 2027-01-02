---
api_specs:
- filename: scrapa-app-batches-api-openapi.yml
  format: yaml
  label: Scrapa Batches API
  slug: scrapa-app-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-batches-api-openapi.yml
- filename: scrapa-app-map-api-openapi.yml
  format: yaml
  label: Scrapa Map API
  slug: scrapa-app-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-map-api-openapi.yml
- filename: scrapa-app-scrape-api-openapi.yml
  format: yaml
  label: Scrapa Scrape API
  slug: scrapa-app-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-scrape-api-openapi.yml
- filename: scrapa-app-search-api-openapi.yml
  format: yaml
  label: Scrapa Search API
  slug: scrapa-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-search-api-openapi.yml
- filename: scrapa-app-sessions-api-openapi.yml
  format: yaml
  label: Scrapa Sessions API
  slug: scrapa-app-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-sessions-api-openapi.yml
- filename: scrapa-app-usage-api-openapi.yml
  format: yaml
  label: Scrapa Usage API
  slug: scrapa-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scrapa.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 17:53:54 2027 GMT
  host: scrapa.app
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
- cert_expires: Jan 29 18:04:28 2027 GMT
  host: docs.scrapa.app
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
- cert_expires: Mar 15 14:51:14 2027 GMT
  host: api.scrapa.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Scrapa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrapa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Scrapa
provider_slug: scrapa-app
slug: scrapa-app-domain-security
source_filename: scrapa-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrapa.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:53:54 2027 GMT\n  hsts: false\n- host: docs.scrapa.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:04:28 2027 GMT\n  hsts: false\n- host: api.scrapa.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 14:51:14 2027 GMT\n  hsts: null\ndomains:\n- domain: scrapa.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrapa-app/security/scrapa-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Web Scraping
- Automation
- Data Extraction
- Software-as-a-Service
---
