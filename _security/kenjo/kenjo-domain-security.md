---
api_specs:
- filename: kenjo-attendance-api-openapi.yml
  format: yaml
  label: Kenjo Attendance API
  slug: kenjo-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kenjo/openapi/kenjo-attendance-api-openapi.yml
- filename: kenjo-authentication-api-openapi.yml
  format: yaml
  label: Kenjo Authentication API
  slug: kenjo-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kenjo/openapi/kenjo-authentication-api-openapi.yml
- filename: kenjo-compensation-api-openapi.yml
  format: yaml
  label: Kenjo Compensation API
  slug: kenjo-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kenjo/openapi/kenjo-compensation-api-openapi.yml
- filename: kenjo-documents-api-openapi.yml
  format: yaml
  label: Kenjo Documents API
  slug: kenjo-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kenjo/openapi/kenjo-documents-api-openapi.yml
- filename: kenjo-employees-api-openapi.yml
  format: yaml
  label: Kenjo Employees API
  slug: kenjo-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kenjo/openapi/kenjo-employees-api-openapi.yml
- filename: kenjo-organization-api-openapi.yml
  format: yaml
  label: Kenjo Organization API
  slug: kenjo-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kenjo/openapi/kenjo-organization-api-openapi.yml
- filename: kenjo-recruiting-api-openapi.yml
  format: yaml
  label: Kenjo Recruiting API
  slug: kenjo-recruiting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kenjo/openapi/kenjo-recruiting-api-openapi.yml
- filename: kenjo-time-off-api-openapi.yml
  format: yaml
  label: Kenjo Time Off API
  slug: kenjo-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kenjo/openapi/kenjo-time-off-api-openapi.yml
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
  domain: kenjo.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jun  7 13:08:42 2027 GMT
  host: www.kenjo.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: kenjo.readme.io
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
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.kenjo.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kenjo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kenjo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kenjo
provider_slug: kenjo
slug: kenjo-domain-security
source_filename: kenjo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kenjo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 13:08:42 2027 GMT\n  hsts: false\n- host: kenjo.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kenjo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kenjo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kenjo/security/kenjo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- Employee Management
- HR Software
- Time Tracking
- Absence Management
- Payroll
- Recruiting
---
