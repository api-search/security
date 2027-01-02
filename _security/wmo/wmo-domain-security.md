---
api_specs:
- filename: wmo-jobs-api-openapi.yml
  format: yaml
  label: World Meteorological Organization Jobs API
  slug: wmo-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wmo/openapi/wmo-jobs-api-openapi.yml
- filename: wmo-pywcmp-wis2-wcmp2-ets-api-openapi.yml
  format: yaml
  label: World Meteorological Organization Pywcmp Wis2 Wcmp2 Ets API
  slug: wmo-pywcmp-wis2-wcmp2-ets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wmo/openapi/wmo-pywcmp-wis2-wcmp2-ets-api-openapi.yml
- filename: wmo-pywcmp-wis2-wcmp2-kpi-api-openapi.yml
  format: yaml
  label: World Meteorological Organization Pywcmp Wis2 Wcmp2 Kpi API
  slug: wmo-pywcmp-wis2-wcmp2-kpi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wmo/openapi/wmo-pywcmp-wis2-wcmp2-kpi-api-openapi.yml
- filename: wmo-server-api-openapi.yml
  format: yaml
  label: World Meteorological Organization Server API
  slug: wmo-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wmo/openapi/wmo-server-api-openapi.yml
- filename: wmo-wis2-discovery-metadata-api-openapi.yml
  format: yaml
  label: World Meteorological Organization Wis2 Discovery Metadata API
  slug: wmo-wis2-discovery-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wmo/openapi/wmo-wis2-discovery-metadata-api-openapi.yml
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
  domain: wmo.int
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 09:43:52 2027 GMT
  host: wmo.int
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 20:52:18 2027 GMT
  host: worldweather.wmo.int
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 24 10:53:24 2027 GMT
  host: oscar.wmo.int
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: World Meteorological Organization Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for World Meteorological Organization, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: World Meteorological Organization
provider_slug: wmo
slug: wmo-domain-security
source_filename: wmo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wmo.int\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:43:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: worldweather.wmo.int\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 20:52:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: oscar.wmo.int\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 10:53:24 2027 GMT\n  hsts: false\ndomains:\n- domain: wmo.int\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wmo/security/wmo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Weather
- Climate
- Hydrology
- Meteorology
- International Organization
- United Nations
- Open Data
---
