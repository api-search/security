---
api_specs:
- filename: manticore-index-api-openapi.yml
  format: yaml
  label: Manticore Search Index API
  slug: manticore-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manticore/openapi/manticore-index-api-openapi.yml
- filename: manticore-search-api-openapi.yml
  format: yaml
  label: Manticore Search API
  slug: manticore-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manticore/openapi/manticore-search-api-openapi.yml
- filename: manticore-utils-api-openapi.yml
  format: yaml
  label: Manticore Search Utils API
  slug: manticore-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manticore/openapi/manticore-utils-api-openapi.yml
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
  domain: manticoresearch.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 07:38:06 2027 GMT
  host: manticoresearch.com
  hsts: false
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
- cert_expires: Feb  6 02:03:58 2027 GMT
  host: manual.manticoresearch.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Manticore Search Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Manticore Search, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Manticore Search
provider_slug: manticore
slug: manticore-domain-security
source_filename: manticore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: manticoresearch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:38:06 2027 GMT\n  hsts: false\n- host: manual.manticoresearch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 02:03:58 2027 GMT\n  hsts: false\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: manticoresearch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manticore/security/manticore-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Search
- Full-Text Search
- Vector Search
- Elasticsearch Compatible
- Open Source
- Database
---
