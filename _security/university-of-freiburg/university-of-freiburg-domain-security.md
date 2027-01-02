---
api_specs:
- filename: university-of-freiburg-institutions-api-openapi.yml
  format: yaml
  label: University of Freiburg Institutions API
  slug: university-of-freiburg-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-freiburg/openapi/university-of-freiburg-institutions-api-openapi.yml
- filename: university-of-freiburg-persons-api-openapi.yml
  format: yaml
  label: University of Freiburg Persons API
  slug: university-of-freiburg-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-freiburg/openapi/university-of-freiburg-persons-api-openapi.yml
- filename: university-of-freiburg-projects-api-openapi.yml
  format: yaml
  label: University of Freiburg Projects API
  slug: university-of-freiburg-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-freiburg/openapi/university-of-freiburg-projects-api-openapi.yml
- filename: university-of-freiburg-publications-api-openapi.yml
  format: yaml
  label: University of Freiburg Publications API
  slug: university-of-freiburg-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-freiburg/openapi/university-of-freiburg-publications-api-openapi.yml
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
  domain: uni-freiburg.de
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Apr 19 07:11:07 2027 GMT
  host: www.uni-freiburg.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 10:30:55 2027 GMT
  host: freidok.uni-freiburg.de
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 14:04:50 2027 GMT
  host: freidata.uni-freiburg.de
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
name: University of Freiburg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Freiburg, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Freiburg
provider_slug: university-of-freiburg
slug: university-of-freiburg-domain-security
source_filename: university-of-freiburg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uni-freiburg.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 07:11:07 2027 GMT\n  hsts: false\n- host: freidok.uni-freiburg.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 10:30:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: freidata.uni-freiburg.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 14:04:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: uni-freiburg.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-freiburg/security/university-of-freiburg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Research
- Research Data
- Open Data
- Library
- Repository
- OAI-PMH
- Identity Federation
- Germany
---
