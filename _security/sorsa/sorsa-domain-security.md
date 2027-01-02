---
api_specs:
- filename: sorsa-community-api-openapi.yml
  format: yaml
  label: Sorsa Community API
  slug: sorsa-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorsa/openapi/sorsa-community-api-openapi.yml
- filename: sorsa-lists-api-openapi.yml
  format: yaml
  label: Sorsa Lists API
  slug: sorsa-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorsa/openapi/sorsa-lists-api-openapi.yml
- filename: sorsa-search-api-openapi.yml
  format: yaml
  label: Sorsa Search API
  slug: sorsa-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorsa/openapi/sorsa-search-api-openapi.yml
- filename: sorsa-sorsa-info-crypto-related-api-openapi.yml
  format: yaml
  label: Sorsa Info Crypto Related API
  slug: sorsa-sorsa-info-crypto-related-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorsa/openapi/sorsa-sorsa-info-crypto-related-api-openapi.yml
- filename: sorsa-technical-endpoints-api-openapi.yml
  format: yaml
  label: Sorsa Technical Endpoints API
  slug: sorsa-technical-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorsa/openapi/sorsa-technical-endpoints-api-openapi.yml
- filename: sorsa-tweets-api-openapi.yml
  format: yaml
  label: Sorsa Tweets API
  slug: sorsa-tweets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorsa/openapi/sorsa-tweets-api-openapi.yml
- filename: sorsa-users-data-api-openapi.yml
  format: yaml
  label: Sorsa Users Data API
  slug: sorsa-users-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorsa/openapi/sorsa-users-data-api-openapi.yml
- filename: sorsa-verification-api-openapi.yml
  format: yaml
  label: Sorsa Verification API
  slug: sorsa-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorsa/openapi/sorsa-verification-api-openapi.yml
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
  domain: sorsa.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 18:46:58 2027 GMT
  host: sorsa.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 18:46:58 2027 GMT
  host: docs.sorsa.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 21 20:11:13 2027 GMT
  host: api.sorsa.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sorsa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sorsa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Sorsa
provider_slug: sorsa
slug: sorsa-domain-security
source_filename: sorsa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sorsa.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:46:58 2027 GMT\n  hsts: false\n- host: docs.sorsa.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:46:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sorsa.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:11:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sorsa.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n \
  \ dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sorsa/security/sorsa-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Twitter
- X
- Social Media
- Data Extraction
- Real-Time
---
