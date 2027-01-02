---
api_specs:
- filename: hydrafetch-com-brand-api-openapi.yml
  format: yaml
  label: hydrafetch-com Brand API
  slug: hydrafetch-com-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrafetch-com/openapi/hydrafetch-com-brand-api-openapi.yml
- filename: hydrafetch-com-crawl-batch-api-openapi.yml
  format: yaml
  label: hydrafetch-com Crawl & batch API
  slug: hydrafetch-com-crawl-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrafetch-com/openapi/hydrafetch-com-crawl-batch-api-openapi.yml
- filename: hydrafetch-com-extract-api-openapi.yml
  format: yaml
  label: hydrafetch-com Extract API
  slug: hydrafetch-com-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrafetch-com/openapi/hydrafetch-com-extract-api-openapi.yml
- filename: hydrafetch-com-feedback-api-openapi.yml
  format: yaml
  label: hydrafetch-com Feedback API
  slug: hydrafetch-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrafetch-com/openapi/hydrafetch-com-feedback-api-openapi.yml
- filename: hydrafetch-com-logo-api-openapi.yml
  format: yaml
  label: hydrafetch-com Logo API
  slug: hydrafetch-com-logo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrafetch-com/openapi/hydrafetch-com-logo-api-openapi.yml
- filename: hydrafetch-com-media-api-openapi.yml
  format: yaml
  label: hydrafetch-com Media API
  slug: hydrafetch-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrafetch-com/openapi/hydrafetch-com-media-api-openapi.yml
- filename: hydrafetch-com-scrape-api-openapi.yml
  format: yaml
  label: hydrafetch-com Scrape API
  slug: hydrafetch-com-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrafetch-com/openapi/hydrafetch-com-scrape-api-openapi.yml
- filename: hydrafetch-com-search-api-openapi.yml
  format: yaml
  label: hydrafetch-com Search API
  slug: hydrafetch-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydrafetch-com/openapi/hydrafetch-com-search-api-openapi.yml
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
  domain: hydrafetch.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 21:44:15 2027 GMT
  host: hydrafetch.com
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
- cert_expires: Mar  2 14:16:24 2027 GMT
  host: docs.hydrafetch.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  2 14:42:25 2027 GMT
  host: api.hydrafetch.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: hydrafetch-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for hydrafetch-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: hydrafetch-com
provider_slug: hydrafetch-com
slug: hydrafetch-com-domain-security
source_filename: hydrafetch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hydrafetch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:44:15 2027 GMT\n  hsts: false\n- host: docs.hydrafetch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:16:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hydrafetch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:42:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hydrafetch.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hydrafetch-com/security/hydrafetch-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Web Scraping
- Data Extraction
- Automation
- Markdown
---
