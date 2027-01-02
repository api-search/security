---
api_specs:
- filename: isbndb-books-api-openapi.yml
  format: yaml
  label: ISBNdb Books API
  slug: isbndb-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbndb/openapi/isbndb-books-api-openapi.yml
- filename: isbndb-feed-api-openapi.yml
  format: yaml
  label: ISBNdb Feed API
  slug: isbndb-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbndb/openapi/isbndb-feed-api-openapi.yml
- filename: isbndb-publisher-api-openapi.yml
  format: yaml
  label: ISBNdb Publisher API
  slug: isbndb-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbndb/openapi/isbndb-publisher-api-openapi.yml
- filename: isbndb-search-api-openapi.yml
  format: yaml
  label: ISBNdb Search API
  slug: isbndb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbndb/openapi/isbndb-search-api-openapi.yml
- filename: isbndb-stats-api-openapi.yml
  format: yaml
  label: ISBNdb Stats API
  slug: isbndb-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbndb/openapi/isbndb-stats-api-openapi.yml
- filename: isbndb-subject-api-openapi.yml
  format: yaml
  label: ISBNdb Subject API
  slug: isbndb-subject-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbndb/openapi/isbndb-subject-api-openapi.yml
- filename: isbndb-account-api-openapi.yml
  format: yaml
  label: ISBNdb Account API
  slug: isbndb-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbndb/openapi/isbndb-account-api-openapi.yml
- filename: isbndb-author-api-openapi.yml
  format: yaml
  label: ISBNdb Author API
  slug: isbndb-author-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbndb/openapi/isbndb-author-api-openapi.yml
- filename: isbndb-thema-api-openapi.yml
  format: yaml
  label: ISBNdb Thema API
  slug: isbndb-thema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbndb/openapi/isbndb-thema-api-openapi.yml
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
  domain: isbndb.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 17:23:13 2027 GMT
  host: isbndb.com
  hsts: null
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
- cert_expires: Feb 24 17:46:13 2027 GMT
  host: api2.isbndb.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ISBNdb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ISBNdb, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ISBNdb
provider_slug: isbndb
slug: isbndb-domain-security
source_filename: isbndb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: isbndb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:23:13 2027 GMT\n  hsts: null\n- host: api2.isbndb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:46:13 2027 GMT\n  hsts: null\ndomains:\n- domain: isbndb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/isbndb/security/isbndb-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Books
- ISBN
- Publishing
- Metadata
- Library
- Bibliography
---
