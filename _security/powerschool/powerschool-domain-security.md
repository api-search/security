---
api_specs:
- filename: powerschool-authentication-api-openapi.yml
  format: yaml
  label: PowerSchool Authentication API
  slug: powerschool-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerschool/openapi/powerschool-authentication-api-openapi.yml
- filename: powerschool-courses-api-openapi.yml
  format: yaml
  label: PowerSchool Courses API
  slug: powerschool-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerschool/openapi/powerschool-courses-api-openapi.yml
- filename: powerschool-district-api-openapi.yml
  format: yaml
  label: PowerSchool District API
  slug: powerschool-district-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerschool/openapi/powerschool-district-api-openapi.yml
- filename: powerschool-metadata-api-openapi.yml
  format: yaml
  label: PowerSchool Metadata API
  slug: powerschool-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerschool/openapi/powerschool-metadata-api-openapi.yml
- filename: powerschool-powerquery-api-openapi.yml
  format: yaml
  label: PowerSchool PowerQuery API
  slug: powerschool-powerquery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerschool/openapi/powerschool-powerquery-api-openapi.yml
- filename: powerschool-schools-api-openapi.yml
  format: yaml
  label: PowerSchool Schools API
  slug: powerschool-schools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerschool/openapi/powerschool-schools-api-openapi.yml
- filename: powerschool-sections-api-openapi.yml
  format: yaml
  label: PowerSchool Sections API
  slug: powerschool-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerschool/openapi/powerschool-sections-api-openapi.yml
- filename: powerschool-students-api-openapi.yml
  format: yaml
  label: PowerSchool Students API
  slug: powerschool-students-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerschool/openapi/powerschool-students-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "entrust.net"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: powerschool.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: www.powerschool.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: support.powerschool.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PowerSchool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PowerSchool, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PowerSchool
provider_slug: powerschool
slug: powerschool-domain-security
source_filename: powerschool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.powerschool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.powerschool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: powerschool.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/powerschool/security/powerschool-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- K-12
- Education
- Student Information System
- SIS
- Students
- Grades
- Attendance
- Enrollment
- Scheduling
- EdTech
---
