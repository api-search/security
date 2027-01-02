---
api_specs:
- filename: workwell-technologies-punch-reports-api-openapi.yml
  format: yaml
  label: Workwell Technologies Punch Reports API
  slug: workwell-technologies-punch-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwell-technologies/openapi/workwell-technologies-punch-reports-api-openapi.yml
- filename: workwell-technologies-timecards-api-openapi.yml
  format: yaml
  label: Workwell Technologies Timecards API
  slug: workwell-technologies-timecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwell-technologies/openapi/workwell-technologies-timecards-api-openapi.yml
- filename: workwell-technologies-users-api-openapi.yml
  format: yaml
  label: Workwell Technologies Users API
  slug: workwell-technologies-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwell-technologies/openapi/workwell-technologies-users-api-openapi.yml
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
  domain: workwelltech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - docusign
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zendesk.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 19 15:07:29 2027 GMT
  host: workwelltech.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 10:40:51 2027 GMT
  host: uattend.zendesk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: api.workwelltech.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workwell Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workwell Technologies, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Workwell Technologies
provider_slug: workwell-technologies
slug: workwell-technologies-domain-security
source_filename: workwell-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: workwelltech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:07:29 2027 GMT\n  hsts: false\n- host: uattend.zendesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:40:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.workwelltech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: workwelltech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - docusign\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ zendesk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workwell-technologies/security/workwell-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Workforce Management
- Time Tracking
- Attendance
- Payroll
- Human Resources
- Time Clocks
- Biometrics
- Scheduling
---
