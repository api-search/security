---
api_specs:
- filename: thatch-health-deductions-api-openapi.yml
  format: yaml
  label: Thatch Health Deductions API
  slug: thatch-health-deductions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thatch-health/openapi/thatch-health-deductions-api-openapi.yml
- filename: thatch-health-employees-api-openapi.yml
  format: yaml
  label: Thatch Health Employees API
  slug: thatch-health-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thatch-health/openapi/thatch-health-employees-api-openapi.yml
- filename: thatch-health-employer-onboarding-sessions-api-openapi.yml
  format: yaml
  label: Thatch Health Employer onboarding sessions API
  slug: thatch-health-employer-onboarding-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thatch-health/openapi/thatch-health-employer-onboarding-sessions-api-openapi.yml
- filename: thatch-health-employers-api-openapi.yml
  format: yaml
  label: Thatch Health Employers API
  slug: thatch-health-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thatch-health/openapi/thatch-health-employers-api-openapi.yml
- filename: thatch-health-enrollments-api-openapi.yml
  format: yaml
  label: Thatch Health Enrollments API
  slug: thatch-health-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thatch-health/openapi/thatch-health-enrollments-api-openapi.yml
- filename: thatch-health-members-api-openapi.yml
  format: yaml
  label: Thatch Health Members API
  slug: thatch-health-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thatch-health/openapi/thatch-health-members-api-openapi.yml
- filename: thatch-health-pay-schedules-api-openapi.yml
  format: yaml
  label: Thatch Health Pay Schedules API
  slug: thatch-health-pay-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thatch-health/openapi/thatch-health-pay-schedules-api-openapi.yml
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
  domain: thatch.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - notion
  - openai
  - slack
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: thatchcloud.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  5 10:49:37 2027 GMT
  host: thatch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 09:05:59 2027 GMT
  host: docs.thatch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 14:26:49 2027 GMT
  host: partners.thatchcloud.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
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
name: Thatch Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thatch Health, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Thatch Health
provider_slug: thatch-health
slug: thatch-health-domain-security
source_filename: thatch-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thatch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 10:49:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.thatch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:05:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: partners.thatchcloud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:26:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thatch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - notion\n  - openai\n  - slack\n  - stripe\n  - twilio\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: thatchcloud.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thatch-health/security/thatch-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Health Benefits
- ICHRA
- Insurance
- Payroll
- Embedded Benefits
- Human Resources
---
