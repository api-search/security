---
api_specs:
- filename: mcmaster-people-api-openapi.yml
  format: yaml
  label: McMaster University People API
  slug: mcmaster-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcmaster/openapi/mcmaster-people-api-openapi.yml
- filename: mcmaster-publications-api-openapi.yml
  format: yaml
  label: McMaster University Publications API
  slug: mcmaster-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcmaster/openapi/mcmaster-publications-api-openapi.yml
- filename: mcmaster-search-api-openapi.yml
  format: yaml
  label: McMaster University Search API
  slug: mcmaster-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcmaster/openapi/mcmaster-search-api-openapi.yml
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
  domain: mcmaster.ca
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: www.mcmaster.ca
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: macsphere.mcmaster.ca
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 13:08:13 2027 GMT
  host: uts.mcmaster.ca
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: McMaster University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for McMaster University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: McMaster University
provider_slug: mcmaster
slug: mcmaster-domain-security
source_filename: mcmaster-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mcmaster.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: false\n- host: macsphere.mcmaster.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: uts.mcmaster.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 13:08:13 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: mcmaster.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/mcmaster/security/mcmaster-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Canada
- Ontario
- Research
- Research Data
- Research Repository
- Identity Federation
- Scholarly Communication
- Open Access
- Library
- Course Catalog
---
