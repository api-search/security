---
api_specs:
- filename: scraper-api-structured-api-openapi.yml
  format: yaml
  label: ScraperAPI Structured API
  slug: scraper-api-structured-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scraper-api/openapi/scraper-api-structured-api-openapi.yml
- filename: scraper-api-sync-api-openapi.yml
  format: yaml
  label: ScraperAPI Sync API
  slug: scraper-api-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scraper-api/openapi/scraper-api-sync-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scraperapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Jan 28 09:50:50 2027 GMT
  host: www.scraperapi.com
  hsts: false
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
- cert_expires: Feb 23 06:37:07 2027 GMT
  host: api.scraperapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 11:58:46 2027 GMT
  host: async.scraperapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ScraperAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScraperAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ScraperAPI
provider_slug: scraper-api
slug: scraper-api-domain-security
source_filename: scraper-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.scraperapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:50:50 2027 GMT\n  hsts: false\n- host: api.scraperapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:37:07 2027 GMT\n  hsts: null\n- host: async.scraperapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:58:46 2027 GMT\n  hsts: null\ndomains:\n- domain: scraperapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scraper-api/security/scraper-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data Extraction
- Proxies
- Web Scraping
---
