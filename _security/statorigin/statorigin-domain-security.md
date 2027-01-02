---
api_specs:
- filename: statorigin-indicators-api-openapi.yml
  format: yaml
  label: StatOrigin Indicators API
  slug: statorigin-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-indicators-api-openapi.yml
- filename: statorigin-industries-api-openapi.yml
  format: yaml
  label: StatOrigin Industries API
  slug: statorigin-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-industries-api-openapi.yml
- filename: statorigin-regions-api-openapi.yml
  format: yaml
  label: StatOrigin Regions API
  slug: statorigin-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-regions-api-openapi.yml
- filename: statorigin-search-api-openapi.yml
  format: yaml
  label: StatOrigin Search API
  slug: statorigin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-search-api-openapi.yml
- filename: statorigin-sources-api-openapi.yml
  format: yaml
  label: StatOrigin Sources API
  slug: statorigin-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-sources-api-openapi.yml
- filename: statorigin-statistics-api-openapi.yml
  format: yaml
  label: StatOrigin Statistics API
  slug: statorigin-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statorigin/openapi/statorigin-statistics-api-openapi.yml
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
  domain: statorigin.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 09:47:45 2027 GMT
  host: statorigin.org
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StatOrigin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StatOrigin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: StatOrigin
provider_slug: statorigin
slug: statorigin-domain-security
source_filename: statorigin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: statorigin.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:47:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: statorigin.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statorigin/security/statorigin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Statistics
- OpenAPI
- Free
---
