---
api_specs:
- filename: travelers-claims-api-openapi.yml
  format: yaml
  label: Travelers Claims API
  slug: travelers-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelers/openapi/travelers-claims-api-openapi.yml
- filename: travelers-policies-api-openapi.yml
  format: yaml
  label: Travelers Policies API
  slug: travelers-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelers/openapi/travelers-policies-api-openapi.yml
- filename: travelers-quoting-api-openapi.yml
  format: yaml
  label: Travelers Quoting API
  slug: travelers-quoting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelers/openapi/travelers-quoting-api-openapi.yml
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
  domain: travelers.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - openai
  - postman
  - twilio
hosts:
- cert_expires: Feb  7 17:50:59 2027 GMT
  host: www.travelers.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 17:25:28 2027 GMT
  host: developer.travelers.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 08:00:13 2027 GMT
  host: api.travelers.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Travelers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Travelers, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Travelers
provider_slug: travelers
slug: travelers-domain-security
source_filename: travelers-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.travelers.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:50:59 2027 GMT\n  hsts: false\n- host: developer.travelers.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 17:25:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.travelers.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:00:13 2027 GMT\n  hsts: null\ndomains:\n- domain: travelers.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - postman\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/travelers/security/travelers-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Property and Casualty
- Commercial Insurance
- Claims
- Fintech
- Fortune 500
- Agency Distribution
- Auto Insurance
- Bond and Specialty
- Business Insurance
- Cyber Insurance
- Dow Jones Industrial Average
- Homeowners
- Personal Insurance
- Risk Management
- Surety
- Telematics
- Workers Compensation
---
