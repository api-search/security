---
api_specs:
- filename: mukoko-com-news-api-openapi.yml
  format: yaml
  label: Mukoko News API
  slug: mukoko-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mukoko-com/openapi/mukoko-com-news-api-openapi.yml
- filename: mukoko-com-service-api-openapi.yml
  format: yaml
  label: Mukoko Service API
  slug: mukoko-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mukoko-com/openapi/mukoko-com-service-api-openapi.yml
- filename: mukoko-com-weather-api-openapi.yml
  format: yaml
  label: Mukoko Weather API
  slug: mukoko-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mukoko-com/openapi/mukoko-com-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mukoko.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 20:15:40 2027 GMT
  host: www.mukoko.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  5 08:01:25 2027 GMT
  host: docs.mukoko.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 02:02:53 2027 GMT
  host: api.mukoko.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mukoko Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mukoko, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Mukoko
provider_slug: mukoko-com
slug: mukoko-com-domain-security
source_filename: mukoko-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mukoko.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 20:15:40 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.mukoko.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 08:01:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mukoko.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:02:53 2027 GMT\n  hsts: null\ndomains:\n- domain: mukoko.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mukoko-com/security/mukoko-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Super App
- Africa
- Event
- Weather
- News
---
