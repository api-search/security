---
api_specs:
- filename: breathe-hr-absences-api-openapi.yml
  format: yaml
  label: Breathe HR Absences API
  slug: breathe-hr-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breathe-hr/openapi/breathe-hr-absences-api-openapi.yml
- filename: breathe-hr-account-api-openapi.yml
  format: yaml
  label: Breathe HR Account API
  slug: breathe-hr-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breathe-hr/openapi/breathe-hr-account-api-openapi.yml
- filename: breathe-hr-employees-api-openapi.yml
  format: yaml
  label: Breathe HR Employees API
  slug: breathe-hr-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breathe-hr/openapi/breathe-hr-employees-api-openapi.yml
- filename: breathe-hr-holidays-api-openapi.yml
  format: yaml
  label: Breathe HR Holidays API
  slug: breathe-hr-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breathe-hr/openapi/breathe-hr-holidays-api-openapi.yml
- filename: breathe-hr-sicknesses-api-openapi.yml
  format: yaml
  label: Breathe HR Sicknesses API
  slug: breathe-hr-sicknesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breathe-hr/openapi/breathe-hr-sicknesses-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: breathehr.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 14 13:36:32 2027 GMT
  host: www.breathehr.com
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
- cert_expires: May 25 00:19:08 2027 GMT
  host: developer.breathehr.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 25 00:19:08 2027 GMT
  host: api.breathehr.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Breathe HR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Breathe HR, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Breathe HR
provider_slug: breathe-hr
slug: breathe-hr-domain-security
source_filename: breathe-hr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.breathehr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:36:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.breathehr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 00:19:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.breathehr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 00:19:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: breathehr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/breathe-hr/security/breathe-hr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- Employee Management
- Absence Management
- Holiday Tracking
- Small Business
- United Kingdom
---
