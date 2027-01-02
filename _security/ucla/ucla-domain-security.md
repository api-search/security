---
api_specs:
- filename: ucla-class-sections-api-openapi.yml
  format: yaml
  label: University of California, Los Angeles Class Sections API
  slug: ucla-class-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucla/openapi/ucla-class-sections-api-openapi.yml
- filename: ucla-classes-api-openapi.yml
  format: yaml
  label: University of California, Los Angeles Classes API
  slug: ucla-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucla/openapi/ucla-classes-api-openapi.yml
- filename: ucla-courses-api-openapi.yml
  format: yaml
  label: University of California, Los Angeles Courses API
  slug: ucla-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucla/openapi/ucla-courses-api-openapi.yml
- filename: ucla-dictionary-api-openapi.yml
  format: yaml
  label: University of California, Los Angeles Dictionary API
  slug: ucla-dictionary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucla/openapi/ucla-dictionary-api-openapi.yml
- filename: ucla-ge-foundations-api-openapi.yml
  format: yaml
  label: University of California, Los Angeles GE Foundations API
  slug: ucla-ge-foundations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucla/openapi/ucla-ge-foundations-api-openapi.yml
- filename: ucla-infrastructure-api-openapi.yml
  format: yaml
  label: University of California, Los Angeles Infrastructure API
  slug: ucla-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucla/openapi/ucla-infrastructure-api-openapi.yml
- filename: ucla-myucla-api-openapi.yml
  format: yaml
  label: University of California, Los Angeles My UCLA API
  slug: ucla-myucla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucla/openapi/ucla-myucla-api-openapi.yml
- filename: ucla-production-calendar-jobs-api-openapi.yml
  format: yaml
  label: University of California, Los Angeles Production Calendar Jobs API
  slug: ucla-production-calendar-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucla/openapi/ucla-production-calendar-jobs-api-openapi.yml
- filename: ucla-weather-api-openapi.yml
  format: yaml
  label: University of California, Los Angeles Weather API
  slug: ucla-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucla/openapi/ucla-weather-api-openapi.yml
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
  domain: ucla.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jun 20 06:27:04 2027 GMT
  host: www.ucla.edu
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 22:25:08 2027 GMT
  host: dts.ucla.edu
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: shb.ais.ucla.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of California, Los Angeles Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of California, Los Angeles, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of California, Los Angeles
provider_slug: ucla
slug: ucla-domain-security
source_filename: ucla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ucla.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 06:27:04 2027 GMT\n  hsts: false\n- host: dts.ucla.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 22:25:08 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: shb.ais.ucla.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ucla.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ucla/security/ucla-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United States
- California
- UC System
- Public Research University
- Course Catalog
- Student Information
- Identity Federation
- Research Repository
- Library
- IIIF
- Campus Life
---
