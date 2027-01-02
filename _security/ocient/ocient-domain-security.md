---
api_specs:
- filename: ocient-ocient-http-query-api-api-openapi.yml
  format: yaml
  label: Ocient HTTP Query API
  slug: ocient-ocient-http-query-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocient/openapi/ocient-ocient-http-query-api-api-openapi.yml
- filename: ocient-system-information-rest-endpoints-api-openapi.yml
  format: yaml
  label: Ocient System Information REST Endpoints API
  slug: ocient-system-information-rest-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocient/openapi/ocient-system-information-rest-endpoints-api-openapi.yml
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
  domain: ocient.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
hosts:
- cert_expires: Feb 17 20:03:17 2027 GMT
  host: ocient.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 06:17:21 2027 GMT
  host: docs.ocient.com
  hsts: true
  hsts_max_age: 63072000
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
name: Ocient Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ocient, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ocient
provider_slug: ocient
slug: ocient-domain-security
source_filename: ocient-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ocient.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:03:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ocient.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:17:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ocient.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ocient/security/ocient-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Analytics
- Data Warehouse
- Database
- SQL
- Artificial Intelligence
- Machine Learning
- Big Data
- Geospatial
- A2A
---
