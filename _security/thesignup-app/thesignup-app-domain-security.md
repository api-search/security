---
api_specs:
- filename: thesignup-app-account-api-openapi.yml
  format: yaml
  label: The Sign Up App Account API
  slug: thesignup-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-account-api-openapi.yml
- filename: thesignup-app-ai-api-openapi.yml
  format: yaml
  label: The Sign Up App AI API
  slug: thesignup-app-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-ai-api-openapi.yml
- filename: thesignup-app-audit-log-api-openapi.yml
  format: yaml
  label: The Sign Up App Audit log API
  slug: thesignup-app-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-audit-log-api-openapi.yml
- filename: thesignup-app-connected-agents-api-openapi.yml
  format: yaml
  label: The Sign Up App Connected agents API
  slug: thesignup-app-connected-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-connected-agents-api-openapi.yml
- filename: thesignup-app-days-api-openapi.yml
  format: yaml
  label: The Sign Up App Days API
  slug: thesignup-app-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-days-api-openapi.yml
- filename: thesignup-app-items-api-openapi.yml
  format: yaml
  label: The Sign Up App Items API
  slug: thesignup-app-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-items-api-openapi.yml
- filename: thesignup-app-participants-api-openapi.yml
  format: yaml
  label: The Sign Up App Participants API
  slug: thesignup-app-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-participants-api-openapi.yml
- filename: thesignup-app-signups-api-openapi.yml
  format: yaml
  label: The Sign Up App Signups API
  slug: thesignup-app-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-signups-api-openapi.yml
- filename: thesignup-app-slots-api-openapi.yml
  format: yaml
  label: The Sign Up App Slots API
  slug: thesignup-app-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-slots-api-openapi.yml
- filename: thesignup-app-webhooks-api-openapi.yml
  format: yaml
  label: The Sign Up App Webhooks API
  slug: thesignup-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-webhooks-api-openapi.yml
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
  domain: thesignup.app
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
- cert_expires: Jan 25 05:36:29 2027 GMT
  host: thesignup.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Sign Up App Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Sign Up App, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: The Sign Up App
provider_slug: thesignup-app
slug: thesignup-app-domain-security
source_filename: thesignup-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thesignup.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 05:36:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thesignup.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thesignup-app/security/thesignup-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Event Signup
- Community
- Free Tier
- Education
---
