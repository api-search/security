---
api_specs:
- filename: zoho-people-attendance-api-openapi.yml
  format: yaml
  label: Zoho People Attendance API
  slug: zoho-people-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-people/openapi/zoho-people-attendance-api-openapi.yml
- filename: zoho-people-automation-api-openapi.yml
  format: yaml
  label: Zoho People Automation API
  slug: zoho-people-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-people/openapi/zoho-people-automation-api-openapi.yml
- filename: zoho-people-dashboard-api-openapi.yml
  format: yaml
  label: Zoho People Dashboard API
  slug: zoho-people-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-people/openapi/zoho-people-dashboard-api-openapi.yml
- filename: zoho-people-employee-api-openapi.yml
  format: yaml
  label: Zoho People Employee API
  slug: zoho-people-employee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-people/openapi/zoho-people-employee-api-openapi.yml
- filename: zoho-people-forms-api-openapi.yml
  format: yaml
  label: Zoho People Forms API
  slug: zoho-people-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-people/openapi/zoho-people-forms-api-openapi.yml
- filename: zoho-people-leave-api-openapi.yml
  format: yaml
  label: Zoho People Leave API
  slug: zoho-people-leave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-people/openapi/zoho-people-leave-api-openapi.yml
- filename: zoho-people-time-tracker-api-openapi.yml
  format: yaml
  label: Zoho People Time Tracker API
  slug: zoho-people-time-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-people/openapi/zoho-people-time-tracker-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zoho.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - hubspot
  - openai
  - postman
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zoho.eu
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.zoho.com
  hsts: true
  hsts_max_age: 64072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: people.zoho.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: people.zoho.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zoho People Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoho People, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zoho People
provider_slug: zoho-people
slug: zoho-people-domain-security
source_filename: zoho-people-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoho.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: people.zoho.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\n- host: people.zoho.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zoho.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  - postman\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zoho.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoho-people/security/zoho-people-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRMS
- HRIS
- Employee Management
- Attendance
- Leave Management
- Time Tracking
- Performance Management
- Onboarding
- Zoho
- Authentication
---
