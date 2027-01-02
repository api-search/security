---
api_specs:
- filename: cat-cat-caterpillar-telematics-api-api-openapi.yml
  format: yaml
  label: CAT Caterpillar Telematics API
  slug: cat-cat-caterpillar-telematics-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cat/openapi/cat-cat-caterpillar-telematics-api-api-openapi.yml
- filename: cat-equipment-api-openapi.yml
  format: yaml
  label: CAT Equipment API
  slug: cat-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cat/openapi/cat-equipment-api-openapi.yml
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
  domain: cat.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - twilio
hosts:
- cert_expires: May  6 23:59:59 2027 GMT
  host: digital.cat.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 15 22:50:07 2027 GMT
  host: www.cat.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: services.cat.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CAT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CAT, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CAT
provider_slug: cat
slug: cat-domain-security
source_filename: cat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: digital.cat.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.cat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 22:50:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: services.cat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cat/security/cat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Construction
- Engines
- Equipment
- Heavy Equipment
- Locomotives
- Manufacturing
- Mining
- Telematics
---
