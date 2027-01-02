---
api_specs:
- filename: jaxa-csw-api-openapi.yml
  format: yaml
  label: JAXA CSW API
  slug: jaxa-csw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxa/openapi/jaxa-csw-api-openapi.yml
- filename: jaxa-wcs-api-openapi.yml
  format: yaml
  label: JAXA WCS API
  slug: jaxa-wcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxa/openapi/jaxa-wcs-api-openapi.yml
- filename: jaxa-wms-api-openapi.yml
  format: yaml
  label: JAXA WMS API
  slug: jaxa-wms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxa/openapi/jaxa-wms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jaxa.jp
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - notion
hosts:
- host: jaxa.jp
  https: false
  https_record:
    present: false
- cert_expires: Feb 15 06:42:46 2027 GMT
  host: earth.jaxa.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:39:35 2027 GMT
  host: data.earth.jaxa.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: JAXA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JAXA, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: JAXA
provider_slug: jaxa
slug: jaxa-domain-security
source_filename: jaxa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jaxa.jp\n  https_record:\n    present: false\n  https: false\n- host: earth.jaxa.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:42:46 2027 GMT\n  hsts: false\n- host: data.earth.jaxa.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:39:35 2027 GMT\n  hsts: false\ndomains:\n- domain: jaxa.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jaxa/security/jaxa-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Space
- Satellite
- Earth Observation
- Remote Sensing
- Geospatial
- Climate
- Environment
- Precipitation
- Greenhouse Gas
- Japan
---
