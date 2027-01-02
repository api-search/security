---
api_specs:
- filename: university-of-pennsylvania-accounts-user-api-openapi.yml
  format: yaml
  label: Penn Courses API (Penn Course Alert / Plan / Review / Degree Plan)
  slug: penn-courses
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-pennsylvania/openapi/university-of-pennsylvania-accounts-user-api-openapi.yml
- filename: university-of-pennsylvania-catalog-api-openapi.yml
  format: yaml
  label: University of Pennsylvania Catalog API
  slug: university-of-pennsylvania-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-pennsylvania/openapi/university-of-pennsylvania-catalog-api-openapi.yml
- filename: university-of-pennsylvania-request-api-openapi.yml
  format: yaml
  label: University of Pennsylvania Request API
  slug: university-of-pennsylvania-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-pennsylvania/openapi/university-of-pennsylvania-request-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: upenn.edu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: penncourseplan.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 18:30:46 2027 GMT
  host: www.upenn.edu
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 12:48:19 2027 GMT
  host: penncourseplan.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 10:46:05 2027 GMT
  host: pennclubs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Pennsylvania Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Pennsylvania, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: University of Pennsylvania
provider_slug: university-of-pennsylvania
slug: university-of-pennsylvania-domain-security
source_filename: university-of-pennsylvania-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.upenn.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 18:30:46 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: penncourseplan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:48:19 2027 GMT\n  hsts: false\n- host: pennclubs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 10:46:05 2027 GMT\n  hsts: false\ndomains:\n- domain: upenn.edu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: penncourseplan.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-pennsylvania/security/university-of-pennsylvania-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Higher Education
- University
- Research University
- Ivy League
- United States
- Philadelphia
- Open Data
- Library
- Course Catalog
- Research Repository
- Identity Federation
- OAI-PMH
- Student Developers
---
