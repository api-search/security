---
api_specs:
- filename: push-operations-openapi-generated.yml
  format: yaml
  label: Push Operations API
  slug: push-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/push-operations/openapi/_ae-authored/push-operations-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pushoperations.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - openai
  - postman
hosts:
- cert_expires: Mar  6 11:47:00 2027 GMT
  host: pushoperations.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 15:52:55 2027 GMT
  host: developers.pushoperations.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Push Operations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Push Operations, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Push Operations
provider_slug: push-operations
slug: push-operations-domain-security
source_filename: push-operations-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pushoperations.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:47:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.pushoperations.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 15:52:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pushoperations.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/push-operations/security/push-operations-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payroll
- Human Resources
- Workforce Management
- Software-as-a-Service
- Hospitality
- Company
---
