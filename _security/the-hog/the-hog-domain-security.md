---
api_specs:
- filename: the-hog-company-search-api-openapi.yml
  format: yaml
  label: The Hog Company Search API
  slug: the-hog-company-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-hog/openapi/the-hog-company-search-api-openapi.yml
- filename: the-hog-deep-research-api-openapi.yml
  format: yaml
  label: The Hog Deep Research API
  slug: the-hog-deep-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-hog/openapi/the-hog-deep-research-api-openapi.yml
- filename: the-hog-enrichments-api-openapi.yml
  format: yaml
  label: The Hog Enrichments API
  slug: the-hog-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-hog/openapi/the-hog-enrichments-api-openapi.yml
- filename: the-hog-monitors-api-openapi.yml
  format: yaml
  label: The Hog Monitors API
  slug: the-hog-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-hog/openapi/the-hog-monitors-api-openapi.yml
- filename: the-hog-operations-api-openapi.yml
  format: yaml
  label: The Hog Operations API
  slug: the-hog-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-hog/openapi/the-hog-operations-api-openapi.yml
- filename: the-hog-people-search-api-openapi.yml
  format: yaml
  label: The Hog People Search API
  slug: the-hog-people-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-hog/openapi/the-hog-people-search-api-openapi.yml
- filename: the-hog-scrapers-api-openapi.yml
  format: yaml
  label: The Hog Scrapers API
  slug: the-hog-scrapers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-hog/openapi/the-hog-scrapers-api-openapi.yml
- filename: the-hog-search-api-openapi.yml
  format: yaml
  label: The Hog Search API
  slug: the-hog-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-hog/openapi/the-hog-search-api-openapi.yml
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
  domain: thehog.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 11:57:27 2027 GMT
  host: thehog.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 14:10:25 2027 GMT
  host: docs.thehog.ai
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
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: developer.thehog.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The Hog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Hog, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Hog
provider_slug: the-hog
slug: the-hog-domain-security
source_filename: the-hog-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thehog.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 11:57:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.thehog.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:10:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.thehog.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: thehog.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-hog/security/the-hog-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GTM Intelligence
- Sales Intelligence
- Data Enrichment
- Web Scraping
- People Data
- Company Data
- Deep Research
- Social Monitoring
- MCP
- AI Agents
- Y Combinator
- A2A
---
