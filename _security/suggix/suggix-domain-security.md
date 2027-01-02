---
api_specs:
- filename: suggix-indicators-api-openapi.yml
  format: yaml
  label: Suggix Indicators API
  slug: suggix-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suggix/openapi/suggix-indicators-api-openapi.yml
- filename: suggix-industries-api-openapi.yml
  format: yaml
  label: Suggix Industries API
  slug: suggix-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suggix/openapi/suggix-industries-api-openapi.yml
- filename: suggix-regions-api-openapi.yml
  format: yaml
  label: Suggix Regions API
  slug: suggix-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suggix/openapi/suggix-regions-api-openapi.yml
- filename: suggix-search-api-openapi.yml
  format: yaml
  label: Suggix Search API
  slug: suggix-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suggix/openapi/suggix-search-api-openapi.yml
- filename: suggix-sources-api-openapi.yml
  format: yaml
  label: Suggix Sources API
  slug: suggix-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suggix/openapi/suggix-sources-api-openapi.yml
- filename: suggix-statistics-api-openapi.yml
  format: yaml
  label: Suggix Statistics API
  slug: suggix-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suggix/openapi/suggix-statistics-api-openapi.yml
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
  domain: suggix.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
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
- cert_expires: Jun 16 20:01:30 2027 GMT
  host: www.suggix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 23:01:16 2027 GMT
  host: help.suggix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Suggix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Suggix, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Suggix
provider_slug: suggix
slug: suggix-domain-security
source_filename: suggix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.suggix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 20:01:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.suggix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:01:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: statorigin.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:47:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: suggix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: statorigin.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suggix/security/suggix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software-as-a-Service
- Feedback
- Roadmaps
- Changelog
- Product Management
---
