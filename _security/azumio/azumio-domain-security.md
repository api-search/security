---
api_specs:
- filename: azumio-food-recognition-api-api-openapi.yml
  format: yaml
  label: Azumio Food Recognition API
  slug: azumio-food-recognition-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azumio/openapi/azumio-food-recognition-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azumio.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: caloriemama.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 14:59:47 2027 GMT
  host: azumio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 12:32:06 2027 GMT
  host: dev.caloriemama.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 10:18:38 2027 GMT
  host: api-2445582032290.production.gw.apicast.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Azumio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Azumio, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Azumio
provider_slug: azumio
slug: azumio-domain-security
source_filename: azumio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: azumio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 14:59:47 2027 GMT\n  hsts: false\n- host: dev.caloriemama.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 12:32:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-2445582032290.production.gw.apicast.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 10:18:38 2027 GMT\n  hsts: null\ndomains:\n- domain: azumio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: caloriemama.ai\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/azumio/security/azumio-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Health
- Digital Health
- Nutrition
- Food Recognition
- Machine Learning
- Artificial Intelligence
- Fitness
- Diabetes
---
