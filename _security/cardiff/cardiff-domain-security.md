---
api_specs:
- filename: cardiff-courses-api-openapi.yml
  format: yaml
  label: Cardiff University Courses API
  slug: cardiff-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-courses-api-openapi.yml
- filename: cardiff-clearing-adjustments-api-openapi.yml
  format: yaml
  label: Cardiff University Clearing Adjustments API
  slug: cardiff-clearing-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-clearing-adjustments-api-openapi.yml
- filename: cardiff-groups-api-openapi.yml
  format: yaml
  label: Cardiff University Groups API
  slug: cardiff-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-groups-api-openapi.yml
- filename: cardiff-modules-api-openapi.yml
  format: yaml
  label: Cardiff University Modules API
  slug: cardiff-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-modules-api-openapi.yml
- filename: cardiff-assessments-api-openapi.yml
  format: yaml
  label: Cardiff University Assessments API
  slug: cardiff-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-assessments-api-openapi.yml
- filename: cardiff-occurrences-api-openapi.yml
  format: yaml
  label: Cardiff University Occurrences API
  slug: cardiff-occurrences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-occurrences-api-openapi.yml
- filename: cardiff-rollover-api-openapi.yml
  format: yaml
  label: Cardiff University Rollover API
  slug: cardiff-rollover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-rollover-api-openapi.yml
- filename: cardiff-schools-api-openapi.yml
  format: yaml
  label: Cardiff University Schools API
  slug: cardiff-schools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-schools-api-openapi.yml
- filename: cardiff-subjects-api-openapi.yml
  format: yaml
  label: Cardiff University Subjects API
  slug: cardiff-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-subjects-api-openapi.yml
- filename: cardiff-levels-api-openapi.yml
  format: yaml
  label: Cardiff University Levels API
  slug: cardiff-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-levels-api-openapi.yml
- filename: cardiff-semesters-api-openapi.yml
  format: yaml
  label: Cardiff University Semesters API
  slug: cardiff-semesters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-semesters-api-openapi.yml
- filename: cardiff-qualifications-api-openapi.yml
  format: yaml
  label: Cardiff University Qualifications API
  slug: cardiff-qualifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-qualifications-api-openapi.yml
- filename: cardiff-years-api-openapi.yml
  format: yaml
  label: Cardiff University Years API
  slug: cardiff-years-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-years-api-openapi.yml
- filename: cardiff-publications-api-openapi.yml
  format: yaml
  label: Cardiff University Publications API
  slug: cardiff-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-publications-api-openapi.yml
- filename: cardiff-default-api-openapi.yml
  format: yaml
  label: Cardiff University Echo Default API
  slug: cardiff-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-default-api-openapi.yml
- filename: cardiff-test-api-openapi.yml
  format: yaml
  label: Cardiff University Echo Test API
  slug: cardiff-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardiff/openapi/cardiff-test-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cardiff.ac.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 26 13:25:42 2027 GMT
  host: www.cardiff.ac.uk
  hsts: false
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
- cert_expires: Mar 15 03:39:06 2027 GMT
  host: data.cardiff.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 12:54:12 2027 GMT
  host: api.data.cardiff.ac.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cardiff University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cardiff University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cardiff University
provider_slug: cardiff
slug: cardiff-domain-security
source_filename: cardiff-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cardiff.ac.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 13:25:42 2027 GMT\n  hsts: false\n- host: data.cardiff.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 03:39:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.data.cardiff.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 12:54:12 2027 GMT\n  hsts: null\ndomains:\n- domain: cardiff.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cardiff/security/cardiff-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Public Research University
- United Kingdom
- Wales
- Russell Group
- Open Data
- Course Catalog
- Research Repository
- Identity Federation
- Research Computing
- Publications
---
