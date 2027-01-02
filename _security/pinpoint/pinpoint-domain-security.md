---
api_specs:
- filename: pinpoint-applicants-api-openapi.yml
  format: yaml
  label: Pinpoint Applicants API
  slug: pinpoint-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinpoint/openapi/pinpoint-applicants-api-openapi.yml
- filename: pinpoint-applications-api-openapi.yml
  format: yaml
  label: Pinpoint Applications API
  slug: pinpoint-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinpoint/openapi/pinpoint-applications-api-openapi.yml
- filename: pinpoint-comments-api-openapi.yml
  format: yaml
  label: Pinpoint Comments API
  slug: pinpoint-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinpoint/openapi/pinpoint-comments-api-openapi.yml
- filename: pinpoint-jobs-api-openapi.yml
  format: yaml
  label: Pinpoint Jobs API
  slug: pinpoint-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinpoint/openapi/pinpoint-jobs-api-openapi.yml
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
  domain: pinpointhq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - google
  - microsoft
  - stripe
  - twilio
hosts:
- cert_expires: Jan 26 15:23:56 2027 GMT
  host: www.pinpointhq.com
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
- cert_expires: Jan 21 10:46:09 2027 GMT
  host: developers.pinpointhq.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pinpoint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pinpoint, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pinpoint
provider_slug: pinpoint
slug: pinpoint-domain-security
source_filename: pinpoint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pinpointhq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 15:23:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.pinpointhq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:46:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pinpointhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinpoint/security/pinpoint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Applicant Tracking
- Recruiting
- Hiring
- Human Resources
- JSON:API
---
