---
api_specs:
- filename: krakend-debug-api-openapi.yml
  format: yaml
  label: KrakenD Debug API
  slug: krakend-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/krakend/openapi/krakend-debug-api-openapi.yml
- filename: krakend-health-api-openapi.yml
  format: yaml
  label: KrakenD Health API
  slug: krakend-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/krakend/openapi/krakend-health-api-openapi.yml
- filename: krakend-metrics-api-openapi.yml
  format: yaml
  label: KrakenD Metrics API
  slug: krakend-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/krakend/openapi/krakend-metrics-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: krakend.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 25 13:23:44 2027 GMT
  host: www.krakend.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KrakenD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KrakenD, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: KrakenD
provider_slug: krakend
slug: krakend-domain-security
source_filename: krakend-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.krakend.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 13:23:44 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: krakend.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/krakend/security/krakend-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Aggregation
- API Gateway
- Go
- Open Source
---
