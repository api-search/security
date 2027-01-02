---
api_specs:
- filename: clearspeed-clearspeed-integration-api-api-openapi.yml
  format: yaml
  label: Clearspeed Clearspeed Integration API
  slug: clearspeed-clearspeed-integration-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearspeed/openapi/clearspeed-clearspeed-integration-api-api-openapi.yml
- filename: clearspeed-participant-api-openapi.yml
  format: yaml
  label: Clearspeed Participant API
  slug: clearspeed-participant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearspeed/openapi/clearspeed-participant-api-openapi.yml
- filename: clearspeed-tenants-api-openapi.yml
  format: yaml
  label: Clearspeed Tenants API
  slug: clearspeed-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearspeed/openapi/clearspeed-tenants-api-openapi.yml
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
  domain: clearspeed.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - twilio
hosts:
- cert_expires: Mar  4 04:05:48 2027 GMT
  host: www.clearspeed.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:59:48 2027 GMT
  host: developer.clearspeed.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 07:59:36 2027 GMT
  host: api.us.clearspeed.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Clearspeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clearspeed, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Clearspeed
provider_slug: clearspeed
slug: clearspeed-domain-security
source_filename: clearspeed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clearspeed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 04:05:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.clearspeed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:48 2027 GMT\n  hsts: false\n- host: api.us.clearspeed.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:59:36 2027 GMT\n  hsts: null\ndomains:\n- domain: clearspeed.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clearspeed/security/clearspeed-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Risk Assessment
- Fraud Prevention
- Voice Analytics
- Artificial Intelligence
- Insurance
- Identity Verification
- Screening
- Security
---
