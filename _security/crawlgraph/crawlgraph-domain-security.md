---
api_specs:
- filename: crawlgraph-backlinks-api-openapi.yml
  format: yaml
  label: CrawlGraph Backlinks API
  slug: crawlgraph-backlinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlgraph/openapi/crawlgraph-backlinks-api-openapi.yml
- filename: crawlgraph-changes-api-openapi.yml
  format: yaml
  label: CrawlGraph Changes API
  slug: crawlgraph-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlgraph/openapi/crawlgraph-changes-api-openapi.yml
- filename: crawlgraph-free-key-api-openapi.yml
  format: yaml
  label: CrawlGraph Free Key API
  slug: crawlgraph-free-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlgraph/openapi/crawlgraph-free-key-api-openapi.yml
- filename: crawlgraph-gap-analysis-api-openapi.yml
  format: yaml
  label: CrawlGraph Gap Analysis API
  slug: crawlgraph-gap-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlgraph/openapi/crawlgraph-gap-analysis-api-openapi.yml
- filename: crawlgraph-releases-api-openapi.yml
  format: yaml
  label: CrawlGraph Releases API
  slug: crawlgraph-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlgraph/openapi/crawlgraph-releases-api-openapi.yml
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
  domain: crawlgraph.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 23:38:47 2027 GMT
  host: www.crawlgraph.com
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
- cert_expires: Mar 15 23:38:47 2027 GMT
  host: crawlgraph.com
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
name: CrawlGraph Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CrawlGraph, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: CrawlGraph
provider_slug: crawlgraph
slug: crawlgraph-domain-security
source_filename: crawlgraph-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crawlgraph.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:38:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: crawlgraph.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:38:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: crawlgraph.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crawlgraph/security/crawlgraph-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- SEO
- Backlink Intelligence
- MarTech
- Competitive Intelligence
- Web Data
- Common Crawl
- Link Building
- Developer Tools
- MCP
---
