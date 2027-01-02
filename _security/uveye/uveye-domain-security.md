---
api_specs:
- filename: uveye-appraisal-api-openapi.yml
  format: yaml
  label: UVeye Appraisal API
  slug: uveye-appraisal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uveye/openapi/uveye-appraisal-api-openapi.yml
- filename: uveye-inspections-api-openapi.yml
  format: yaml
  label: UVeye Inspections API
  slug: uveye-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uveye/openapi/uveye-inspections-api-openapi.yml
- filename: uveye-media-api-openapi.yml
  format: yaml
  label: UVeye Media API
  slug: uveye-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uveye/openapi/uveye-media-api-openapi.yml
- filename: uveye-merchandise-api-openapi.yml
  format: yaml
  label: UVeye Merchandise API
  slug: uveye-merchandise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uveye/openapi/uveye-merchandise-api-openapi.yml
- filename: uveye-public-links-api-openapi.yml
  format: yaml
  label: UVeye Public Links API
  slug: uveye-public-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uveye/openapi/uveye-public-links-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uveye.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uveye.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: uveye.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 03:19:25 2027 GMT
  host: api.v1.uveye.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 08:42:37 2027 GMT
  host: api.uveye.dev
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UVeye Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UVeye, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: UVeye
provider_slug: uveye
slug: uveye-domain-security
source_filename: uveye-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uveye.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: false\n- host: api.v1.uveye.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:19:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.uveye.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 08:42:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: uveye.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: uveye.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uveye/security/uveye-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automotive
- Vehicle Inspection
- Artificial Intelligence
- Computer Vision
- Dealership
- Fleet Management
- Auctions and Remarketing
- Automotive Retail
- Inspection Data
- Company
---
