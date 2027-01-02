---
api_specs:
- filename: zh-ch-collector-configuration-api-openapi.yml
  format: yaml
  label: Kanton Zürich Collector configuration API
  slug: zh-ch-collector-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zh-ch/openapi/zh-ch-collector-configuration-api-openapi.yml
- filename: zh-ch-collector-state-api-openapi.yml
  format: yaml
  label: Kanton Zürich Collector state API
  slug: zh-ch-collector-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zh-ch/openapi/zh-ch-collector-state-api-openapi.yml
- filename: zh-ch-funktional-api-openapi.yml
  format: yaml
  label: Kanton Zürich Funktional API
  slug: zh-ch-funktional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zh-ch/openapi/zh-ch-funktional-api-openapi.yml
- filename: zh-ch-online-data-api-openapi.yml
  format: yaml
  label: Kanton Zürich Online Data API
  slug: zh-ch-online-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zh-ch/openapi/zh-ch-online-data-api-openapi.yml
- filename: zh-ch-tests-api-openapi.yml
  format: yaml
  label: Kanton Zürich Tests API
  slug: zh-ch-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zh-ch/openapi/zh-ch-tests-api-openapi.yml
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
  domain: zh.ch
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jun 20 23:59:59 2027 GMT
  host: www.zh.ch
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: geo.zh.ch
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 13:05:19 2027 GMT
  host: datenkatalog.statistik.zh.ch
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kanton Zürich Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kanton Zürich, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kanton Zürich
provider_slug: zh-ch
slug: zh-ch-domain-security
source_filename: zh-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zh.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 23:59:59 2027 GMT\n  hsts: false\n- host: geo.zh.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: datenkatalog.statistik.zh.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:05:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zh.ch\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/zh-ch/security/zh-ch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Government
- Open Data
- Switzerland
- Statistics
- Traffic
- Education
- Geodata
---
