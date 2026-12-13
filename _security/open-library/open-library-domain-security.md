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
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: openlibrary.org
  spf: false
hosts:
- host: openlibrary.org
  https: false
- cert_expires: Jan 15 23:02:07 2027 GMT
  host: covers.openlibrary.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Open Library Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Library, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Open Library
provider_slug: open-library
slug: open-library-domain-security
source_filename: open-library-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openlibrary.org\n  https: false\n- host: covers.openlibrary.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:02:07 2027 GMT\n  hsts: false\ndomains:\n- domain: openlibrary.org\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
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
