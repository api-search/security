---
api_specs:
- filename: library-of-alexandria-com-catalogue-api-openapi.yml
  format: yaml
  label: Library of Alexandria Catalogue API
  slug: library-of-alexandria-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/library-of-alexandria-com/openapi/library-of-alexandria-com-catalogue-api-openapi.yml
- filename: library-of-alexandria-com-free-shelf-api-openapi.yml
  format: yaml
  label: Library of Alexandria Free Shelf API
  slug: library-of-alexandria-com-free-shelf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/library-of-alexandria-com/openapi/library-of-alexandria-com-free-shelf-api-openapi.yml
- filename: library-of-alexandria-com-other-api-openapi.yml
  format: yaml
  label: Library of Alexandria Other API
  slug: library-of-alexandria-com-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/library-of-alexandria-com/openapi/library-of-alexandria-com-other-api-openapi.yml
- filename: library-of-alexandria-com-print-api-openapi.yml
  format: yaml
  label: Library of Alexandria Print API
  slug: library-of-alexandria-com-print-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/library-of-alexandria-com/openapi/library-of-alexandria-com-print-api-openapi.yml
- filename: library-of-alexandria-com-publisher-api-openapi.yml
  format: yaml
  label: Library of Alexandria Publisher API
  slug: library-of-alexandria-com-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/library-of-alexandria-com/openapi/library-of-alexandria-com-publisher-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: libraryofalexandria.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 18:01:00 2027 GMT
  host: libraryofalexandria.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 10:16:50 2027 GMT
  host: api.libraryofalexandria.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Library of Alexandria Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Library of Alexandria, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Library of Alexandria
provider_slug: library-of-alexandria-com
slug: library-of-alexandria-com-domain-security
source_filename: library-of-alexandria-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: libraryofalexandria.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:01:00 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: api.libraryofalexandria.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 10:16:50 2027 GMT\n  hsts: false\ndomains:\n- domain: libraryofalexandria.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/library-of-alexandria-com/security/library-of-alexandria-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Library
- Books
- Summary
- Print
- Open Data
---
