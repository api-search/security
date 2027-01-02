---
api_specs:
- filename: greenbrier-cos-export-api-openapi.yml
  format: yaml
  label: Greenbrier Companies Export API
  slug: greenbrier-cos-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenbrier-cos/openapi/greenbrier-cos-export-api-openapi.yml
- filename: greenbrier-cos-gauge-tables-api-openapi.yml
  format: yaml
  label: Greenbrier Companies Gauge Tables API
  slug: greenbrier-cos-gauge-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenbrier-cos/openapi/greenbrier-cos-gauge-tables-api-openapi.yml
- filename: greenbrier-cos-reporting-marks-api-openapi.yml
  format: yaml
  label: Greenbrier Companies Reporting Marks API
  slug: greenbrier-cos-reporting-marks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenbrier-cos/openapi/greenbrier-cos-reporting-marks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gbrx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - cisco
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Mar  5 01:13:52 2027 GMT
  host: www.gbrx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 04:46:46 2027 GMT
  host: tankcar.gbrx.com
  hsts: true
  hsts_max_age: 157680000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Greenbrier Companies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Greenbrier Companies, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Greenbrier Companies
provider_slug: greenbrier-cos
slug: greenbrier-cos-domain-security
source_filename: greenbrier-cos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gbrx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 01:13:52 2027 GMT\n  hsts: null\n- host: tankcar.gbrx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 04:46:46 2027 GMT\n  hsts: true\n  hsts_max_age: 157680000\ndomains:\n- domain: gbrx.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - cisco\n  - google\n  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greenbrier-cos/security/greenbrier-cos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Rail
- Railcars
- Freight
- Transportation
- Manufacturing
- Leasing
- Logistics
- Tank Cars
- Gauge Tables
- Aftermarket Parts
- Content
- Commerce
---
