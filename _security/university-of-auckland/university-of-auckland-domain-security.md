---
api_specs:
- filename: university-of-auckland-classes-api-openapi.yml
  format: yaml
  label: University of Auckland Classes API
  slug: university-of-auckland-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-auckland/openapi/university-of-auckland-classes-api-openapi.yml
- filename: university-of-auckland-courses-api-api-openapi.yml
  format: yaml
  label: University of Auckland Courses API
  slug: university-of-auckland-courses-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-auckland/openapi/university-of-auckland-courses-api-api-openapi.yml
- filename: university-of-auckland-reference-data-api-api-openapi.yml
  format: yaml
  label: University of Auckland Reference Data API
  slug: university-of-auckland-reference-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-auckland/openapi/university-of-auckland-reference-data-api-api-openapi.yml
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
  domain: auckland.ac.nz
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: www.auckland.ac.nz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 20:42:20 2027 GMT
  host: researchspace.auckland.ac.nz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 14 20:15:45 2027 GMT
  host: iam.auckland.ac.nz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Auckland Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Auckland, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of Auckland
provider_slug: university-of-auckland
slug: university-of-auckland-domain-security
source_filename: university-of-auckland-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.auckland.ac.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: researchspace.auckland.ac.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 26 20:42:20 2027 GMT\n  hsts: false\n- host: iam.auckland.ac.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 14 20:15:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: auckland.ac.nz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-auckland/security/university-of-auckland-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- New Zealand
- Public Research University
- Universitas 21
- Course Catalog
- Student Records
- Research Data
- Research Repository
- Identity Federation
- OAI-PMH
---
