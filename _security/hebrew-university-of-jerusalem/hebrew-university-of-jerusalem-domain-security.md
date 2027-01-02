---
api_specs:
- filename: hebrew-university-of-jerusalem-courses-api-openapi.yml
  format: yaml
  label: Hebrew University of Jerusalem Courses API
  slug: hebrew-university-of-jerusalem-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebrew-university-of-jerusalem/openapi/hebrew-university-of-jerusalem-courses-api-openapi.yml
- filename: hebrew-university-of-jerusalem-organization-api-openapi.yml
  format: yaml
  label: Hebrew University of Jerusalem Organization API
  slug: hebrew-university-of-jerusalem-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebrew-university-of-jerusalem/openapi/hebrew-university-of-jerusalem-organization-api-openapi.yml
- filename: hebrew-university-of-jerusalem-reference-data-api-openapi.yml
  format: yaml
  label: Hebrew University of Jerusalem Reference Data API
  slug: hebrew-university-of-jerusalem-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebrew-university-of-jerusalem/openapi/hebrew-university-of-jerusalem-reference-data-api-openapi.yml
- filename: hebrew-university-of-jerusalem-service-api-openapi.yml
  format: yaml
  label: Hebrew University of Jerusalem Service API
  slug: hebrew-university-of-jerusalem-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebrew-university-of-jerusalem/openapi/hebrew-university-of-jerusalem-service-api-openapi.yml
- filename: hebrew-university-of-jerusalem-specializations-api-openapi.yml
  format: yaml
  label: Hebrew University of Jerusalem Specializations API
  slug: hebrew-university-of-jerusalem-specializations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebrew-university-of-jerusalem/openapi/hebrew-university-of-jerusalem-specializations-api-openapi.yml
- filename: hebrew-university-of-jerusalem-syllabus-api-openapi.yml
  format: yaml
  label: Hebrew University of Jerusalem Syllabus API
  slug: hebrew-university-of-jerusalem-syllabus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebrew-university-of-jerusalem/openapi/hebrew-university-of-jerusalem-syllabus-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "harica.gr"
  - 0 issue "harica.gr"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: huji.ac.il
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jun 19 17:12:42 2027 GMT
  host: en.huji.ac.il
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 22:16:32 2027 GMT
  host: idp.cc.huji.ac.il
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 13:51:21 2027 GMT
  host: cris.huji.ac.il
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hebrew University of Jerusalem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hebrew University of Jerusalem, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hebrew University of Jerusalem
provider_slug: hebrew-university-of-jerusalem
slug: hebrew-university-of-jerusalem-domain-security
source_filename: hebrew-university-of-jerusalem-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.huji.ac.il\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 17:12:42 2027 GMT\n  hsts: false\n- host: idp.cc.huji.ac.il\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 22:16:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cris.huji.ac.il\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 13:51:21 2027 GMT\n  hsts: null\ndomains:\n- domain: huji.ac.il\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"harica.gr\"\n  - 0 issue \"harica.gr\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hebrew-university-of-jerusalem/security/hebrew-university-of-jerusalem-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Research
- Israel
- Jerusalem
- Course Catalog
- Identity Federation
- Research Repository
- Library
- SAML
- OAI-PMH
- Open Access
- Public Research University
---
