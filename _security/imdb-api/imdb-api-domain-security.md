---
api_specs:
- filename: imdb-api-external-api-openapi.yml
  format: yaml
  label: IMDb-API External API
  slug: imdb-api-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imdb-api/openapi/imdb-api-external-api-openapi.yml
- filename: imdb-api-lists-api-openapi.yml
  format: yaml
  label: IMDb-API Lists API
  slug: imdb-api-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imdb-api/openapi/imdb-api-lists-api-openapi.yml
- filename: imdb-api-name-api-openapi.yml
  format: yaml
  label: IMDb-API Name API
  slug: imdb-api-name-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imdb-api/openapi/imdb-api-name-api-openapi.yml
- filename: imdb-api-search-api-openapi.yml
  format: yaml
  label: IMDb-API Search API
  slug: imdb-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imdb-api/openapi/imdb-api-search-api-openapi.yml
- filename: imdb-api-title-api-openapi.yml
  format: yaml
  label: IMDb-API Title API
  slug: imdb-api-title-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imdb-api/openapi/imdb-api-title-api-openapi.yml
- filename: imdb-api-tools-api-openapi.yml
  format: yaml
  label: IMDb-API Tools API
  slug: imdb-api-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imdb-api/openapi/imdb-api-tools-api-openapi.yml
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
  domain: tv-api.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: imdb-api.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 11:19:06 2027 GMT
  host: tv-api.com
  hsts: true
  hsts_max_age: 2592000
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
- host: imdb-api.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: IMDb-API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IMDb-API, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IMDb-API
provider_slug: imdb-api
slug: imdb-api-domain-security
source_filename: imdb-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tv-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:19:06 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: imdb-api.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tv-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: imdb-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imdb-api/security/imdb-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Movies
- TV
- Entertainment
- Metadata
- Ratings
- Public APIs
---
