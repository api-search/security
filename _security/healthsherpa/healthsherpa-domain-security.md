---
api_specs:
- filename: healthsherpa-enrollment-sessions-api-openapi.yml
  format: yaml
  label: HealthSherpa Enrollment Sessions API
  slug: healthsherpa-enrollment-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-enrollment-sessions-api-openapi.yml
- filename: healthsherpa-enrollments-api-openapi.yml
  format: yaml
  label: HealthSherpa Enrollments API
  slug: healthsherpa-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-enrollments-api-openapi.yml
- filename: healthsherpa-quotes-api-openapi.yml
  format: yaml
  label: HealthSherpa Quotes API
  slug: healthsherpa-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-quotes-api-openapi.yml
- filename: healthsherpa-reference-api-openapi.yml
  format: yaml
  label: HealthSherpa Reference API
  slug: healthsherpa-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-reference-api-openapi.yml
- filename: healthsherpa-utility-api-openapi.yml
  format: yaml
  label: HealthSherpa Utility API
  slug: healthsherpa-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-utility-api-openapi.yml
- filename: healthsherpa-policy-status-api-openapi.yml
  format: yaml
  label: HealthSherpa Policy Status API
  slug: healthsherpa-policy-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthsherpa/openapi/healthsherpa-policy-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: healthsherpa.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - openai
hosts:
- cert_expires: Apr  7 16:12:59 2027 GMT
  host: www.healthsherpa.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: one.healthsherpa.com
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
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: api.one.healthsherpa.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HealthSherpa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HealthSherpa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: HealthSherpa
provider_slug: healthsherpa
slug: healthsherpa-domain-security
source_filename: healthsherpa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.healthsherpa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 16:12:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: one.healthsherpa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: false\n- host: api.one.healthsherpa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: healthsherpa.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthsherpa/security/healthsherpa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Health Insurance
- Healthcare
- ACA
- Enrollment
- Quoting
- Insurance
- Enhanced Direct Enrollment
- ICHRA
---
