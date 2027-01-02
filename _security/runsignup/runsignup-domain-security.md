---
api_specs:
- filename: runsignup-corrals-api-openapi.yml
  format: yaml
  label: RunSignup Corrals API
  slug: runsignup-corrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsignup/openapi/runsignup-corrals-api-openapi.yml
- filename: runsignup-divisions-api-openapi.yml
  format: yaml
  label: RunSignup Divisions API
  slug: runsignup-divisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsignup/openapi/runsignup-divisions-api-openapi.yml
- filename: runsignup-donations-api-openapi.yml
  format: yaml
  label: RunSignup Donations API
  slug: runsignup-donations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsignup/openapi/runsignup-donations-api-openapi.yml
- filename: runsignup-participants-api-openapi.yml
  format: yaml
  label: RunSignup Participants API
  slug: runsignup-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsignup/openapi/runsignup-participants-api-openapi.yml
- filename: runsignup-races-api-openapi.yml
  format: yaml
  label: RunSignup Races API
  slug: runsignup-races-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsignup/openapi/runsignup-races-api-openapi.yml
- filename: runsignup-reference-api-openapi.yml
  format: yaml
  label: RunSignup Reference API
  slug: runsignup-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsignup/openapi/runsignup-reference-api-openapi.yml
- filename: runsignup-results-api-openapi.yml
  format: yaml
  label: RunSignup Results API
  slug: runsignup-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsignup/openapi/runsignup-results-api-openapi.yml
- filename: runsignup-teams-api-openapi.yml
  format: yaml
  label: RunSignup Teams API
  slug: runsignup-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsignup/openapi/runsignup-teams-api-openapi.yml
- filename: runsignup-users-api-openapi.yml
  format: yaml
  label: RunSignup Users API
  slug: runsignup-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runsignup/openapi/runsignup-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: runsignup.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - twilio
hosts:
- cert_expires: Feb  6 10:23:44 2027 GMT
  host: runsignup.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RunSignup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RunSignup, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RunSignup
provider_slug: runsignup
slug: runsignup-domain-security
source_filename: runsignup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runsignup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 10:23:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: runsignup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runsignup/security/runsignup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Race Registration
- Event Management
- Running
- Sports
- Fitness
- Timing
- Fundraising
---
