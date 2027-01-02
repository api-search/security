---
api_specs:
- filename: waqi-feed-api-openapi.yml
  format: yaml
  label: World Air Quality Index (WAQI) Feed API
  slug: waqi-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waqi/openapi/waqi-feed-api-openapi.yml
- filename: waqi-map-api-openapi.yml
  format: yaml
  label: World Air Quality Index (WAQI) Map API
  slug: waqi-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waqi/openapi/waqi-map-api-openapi.yml
- filename: waqi-search-api-openapi.yml
  format: yaml
  label: World Air Quality Index (WAQI) Search API
  slug: waqi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waqi/openapi/waqi-search-api-openapi.yml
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
  domain: waqi.info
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
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aqicn.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 14:05:51 2027 GMT
  host: waqi.info
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 24 22:29:13 2027 GMT
  host: aqicn.org
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 13 14:09:03 2027 GMT
  host: api.waqi.info
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: World Air Quality Index (WAQI) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for World Air Quality Index (WAQI), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: World Air Quality Index (WAQI)
provider_slug: waqi
slug: waqi-domain-security
source_filename: waqi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: waqi.info\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 12 14:05:51 2027 GMT\n  hsts: false\n- host: aqicn.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 22:29:13 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\n- host: api.waqi.info\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 13 14:09:03 2027 GMT\n  hsts: null\ndomains:\n- domain: waqi.info\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: aqicn.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/waqi/security/waqi-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Air Quality
- AQI
- Environment
- Pollution
- Real-Time Data
- Weather
- IoT
- Open Data
---
