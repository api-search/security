---
api_specs:
- filename: open-library-covers-api-openapi.yml
  format: yaml
  label: Open Library Covers API
  slug: open-library-covers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-library/openapi/open-library-covers-api-openapi.yml
- filename: open-library-authors-api-openapi.yml
  format: yaml
  label: Open Library Authors API
  slug: open-library-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-library/openapi/open-library-authors-api-openapi.yml
- filename: open-library-editions-api-openapi.yml
  format: yaml
  label: Open Library Editions API
  slug: open-library-editions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-library/openapi/open-library-editions-api-openapi.yml
- filename: open-library-lists-api-openapi.yml
  format: yaml
  label: Open Library Lists API
  slug: open-library-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-library/openapi/open-library-lists-api-openapi.yml
- filename: open-library-recentchanges-json-api-openapi.yml
  format: yaml
  label: Open Library Recentchanges.json API
  slug: open-library-recentchanges-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-library/openapi/open-library-recentchanges-json-api-openapi.yml
- filename: open-library-search-api-openapi.yml
  format: yaml
  label: Open Library Search API
  slug: open-library-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-library/openapi/open-library-search-api-openapi.yml
- filename: open-library-search-json-api-openapi.yml
  format: yaml
  label: Open Library Search.json API
  slug: open-library-search-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-library/openapi/open-library-search-json-api-openapi.yml
- filename: open-library-subjects-api-openapi.yml
  format: yaml
  label: Open Library Subjects API
  slug: open-library-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-library/openapi/open-library-subjects-api-openapi.yml
- filename: open-library-works-api-openapi.yml
  format: yaml
  label: Open Library Works API
  slug: open-library-works-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-library/openapi/open-library-works-api-openapi.yml
- filename: open-library-books-api-openapi.yml
  format: yaml
  label: Open Library Books API
  slug: open-library-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-library/openapi/open-library-books-api-openapi.yml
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
  domain: openlibrary.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 23:06:59 2027 GMT
  host: openlibrary.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:06:32 2027 GMT
  host: covers.openlibrary.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Open Library Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Library, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Open Library
provider_slug: open-library
slug: open-library-domain-security
source_filename: open-library-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openlibrary.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:06:59 2027 GMT\n  hsts: false\n- host: covers.openlibrary.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:06:32 2027 GMT\n  hsts: false\ndomains:\n- domain: openlibrary.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-library/security/open-library-domain-security.yml
summary_line: TLSv1.3
tags:
- Authors
- Books
- Catalog
- Covers
- Library
- Open Data
- Reading Lists
- Search
- Subjects
---
