---
api_specs:
- filename: daosearch-io-booklists-api-openapi.yml
  format: yaml
  label: DaoSearch Booklists API
  slug: daosearch-io-booklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-booklists-api-openapi.yml
- filename: daosearch-io-books-api-openapi.yml
  format: yaml
  label: DaoSearch Books API
  slug: daosearch-io-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-books-api-openapi.yml
- filename: daosearch-io-genres-api-openapi.yml
  format: yaml
  label: DaoSearch Genres API
  slug: daosearch-io-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-genres-api-openapi.yml
- filename: daosearch-io-limits-api-openapi.yml
  format: yaml
  label: DaoSearch Limits API
  slug: daosearch-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-limits-api-openapi.yml
- filename: daosearch-io-me-api-openapi.yml
  format: yaml
  label: DaoSearch Me API
  slug: daosearch-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-me-api-openapi.yml
- filename: daosearch-io-rankings-api-openapi.yml
  format: yaml
  label: DaoSearch Rankings API
  slug: daosearch-io-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-rankings-api-openapi.yml
- filename: daosearch-io-search-api-openapi.yml
  format: yaml
  label: DaoSearch Search API
  slug: daosearch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-search-api-openapi.yml
- filename: daosearch-io-sources-api-openapi.yml
  format: yaml
  label: DaoSearch Sources API
  slug: daosearch-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-sources-api-openapi.yml
- filename: daosearch-io-tags-api-openapi.yml
  format: yaml
  label: DaoSearch Tags API
  slug: daosearch-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: daosearch.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 08:20:51 2027 GMT
  host: daosearch.io
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DaoSearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DaoSearch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DaoSearch
provider_slug: daosearch-io
slug: daosearch-io-domain-security
source_filename: daosearch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: daosearch.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 08:20:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: daosearch.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/daosearch-io/security/daosearch-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Books
- Web Novels
- Chinese Literature
- Search
- Rankings
- Catalog
- MCP
- Read Only
- Publishing
---
