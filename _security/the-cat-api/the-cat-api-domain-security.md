---
api_specs:
- filename: the-cat-api-breeds-api-openapi.yml
  format: yaml
  label: The Cat API Breeds API
  slug: the-cat-api-breeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-cat-api/openapi/the-cat-api-breeds-api-openapi.yml
- filename: the-cat-api-categories-api-openapi.yml
  format: yaml
  label: The Cat API Categories API
  slug: the-cat-api-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-cat-api/openapi/the-cat-api-categories-api-openapi.yml
- filename: the-cat-api-favourites-api-openapi.yml
  format: yaml
  label: The Cat API Favourites API
  slug: the-cat-api-favourites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-cat-api/openapi/the-cat-api-favourites-api-openapi.yml
- filename: the-cat-api-images-api-openapi.yml
  format: yaml
  label: The Cat API Images API
  slug: the-cat-api-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-cat-api/openapi/the-cat-api-images-api-openapi.yml
- filename: the-cat-api-votes-api-openapi.yml
  format: yaml
  label: The Cat API Votes API
  slug: the-cat-api-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-cat-api/openapi/the-cat-api-votes-api-openapi.yml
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
  domain: thecatapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 00:05:10 2027 GMT
  host: thecatapi.com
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
- cert_expires: Jan 31 00:05:10 2027 GMT
  host: api.thecatapi.com
  hsts: null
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
name: The Cat API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Cat API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: The Cat API
provider_slug: the-cat-api
slug: the-cat-api-domain-security
source_filename: the-cat-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thecatapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:05:10 2027 GMT\n  hsts: false\n- host: api.thecatapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:05:10 2027 GMT\n  hsts: null\ndomains:\n- domain: thecatapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-cat-api/security/the-cat-api-domain-security.yml
summary_line: TLSv1.3
tags:
- Animals
- Cats
- Image
- Media
---
