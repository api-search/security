---
api_specs:
- filename: discgolfapi-countries-api-openapi.yml
  format: yaml
  label: DiscGolfAPI Countries API
  slug: discgolfapi-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discgolfapi/openapi/discgolfapi-countries-api-openapi.yml
- filename: discgolfapi-courses-api-openapi.yml
  format: yaml
  label: DiscGolfAPI Courses API
  slug: discgolfapi-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discgolfapi/openapi/discgolfapi-courses-api-openapi.yml
- filename: discgolfapi-metadata-api-openapi.yml
  format: yaml
  label: DiscGolfAPI Metadata API
  slug: discgolfapi-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discgolfapi/openapi/discgolfapi-metadata-api-openapi.yml
- filename: discgolfapi-regions-api-openapi.yml
  format: yaml
  label: DiscGolfAPI Regions API
  slug: discgolfapi-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discgolfapi/openapi/discgolfapi-regions-api-openapi.yml
- filename: discgolfapi-updates-api-openapi.yml
  format: yaml
  label: DiscGolfAPI Updates API
  slug: discgolfapi-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discgolfapi/openapi/discgolfapi-updates-api-openapi.yml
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
  domain: discgolfapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 17:49:12 2027 GMT
  host: discgolfapi.com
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
- cert_expires: Feb 24 17:49:12 2027 GMT
  host: io.discgolfapi.com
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
name: DiscGolfAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DiscGolfAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DiscGolfAPI
provider_slug: discgolfapi
slug: discgolfapi-domain-security
source_filename: discgolfapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: discgolfapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:49:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: io.discgolfapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:49:12 2027 GMT\n  hsts: false\ndomains:\n- domain: discgolfapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/discgolfapi/security/discgolfapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Disc Golf
- Sports
- Courses
- Open Data
- Recreation
---
