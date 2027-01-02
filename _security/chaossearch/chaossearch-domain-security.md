---
api_specs:
- filename: chaossearch-bulkexport-api-openapi.yml
  format: yaml
  label: ChaosSearch Bulkexport API
  slug: chaossearch-bulkexport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaossearch/openapi/chaossearch-bulkexport-api-openapi.yml
- filename: chaossearch-chaossearch-api-api-openapi.yml
  format: yaml
  label: ChaosSearch ChaosSearch API
  slug: chaossearch-chaossearch-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaossearch/openapi/chaossearch-chaossearch-api-api-openapi.yml
- filename: chaossearch-user-api-openapi.yml
  format: yaml
  label: ChaosSearch User API
  slug: chaossearch-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaossearch/openapi/chaossearch-user-api-openapi.yml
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
  domain: chaossearch.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 10 22:04:51 2027 GMT
  host: www.chaossearch.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 29 18:18:45 2027 GMT
  host: docs.chaossearch.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ChaosSearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChaosSearch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChaosSearch
provider_slug: chaossearch
slug: chaossearch-domain-security
source_filename: chaossearch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chaossearch.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:04:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.chaossearch.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:18:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: chaossearch.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chaossearch/security/chaossearch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Observability
- Security
- Data Lake
- Cloud Storage
- ELK
---
