---
api_specs:
- filename: volunteerreminder-com-account-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Account API
  slug: volunteerreminder-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-account-api-openapi.yml
- filename: volunteerreminder-com-billing-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Billing API
  slug: volunteerreminder-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-billing-api-openapi.yml
- filename: volunteerreminder-com-contacts-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Contacts API
  slug: volunteerreminder-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-contacts-api-openapi.yml
- filename: volunteerreminder-com-imports-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Imports API
  slug: volunteerreminder-com-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-imports-api-openapi.yml
- filename: volunteerreminder-com-keys-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Keys API
  slug: volunteerreminder-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-keys-api-openapi.yml
- filename: volunteerreminder-com-pricing-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Pricing API
  slug: volunteerreminder-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-pricing-api-openapi.yml
- filename: volunteerreminder-com-reminders-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Reminders API
  slug: volunteerreminder-com-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-reminders-api-openapi.yml
- filename: volunteerreminder-com-schedules-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Schedules API
  slug: volunteerreminder-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-schedules-api-openapi.yml
- filename: volunteerreminder-com-signups-api-openapi.yml
  format: yaml
  label: Tall Timbers Group LLC Signups API
  slug: volunteerreminder-com-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volunteerreminder-com/openapi/volunteerreminder-com-signups-api-openapi.yml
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
  domain: volunteerreminder.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 14:31:25 2027 GMT
  host: volunteerreminder.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tall Timbers Group LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tall Timbers Group LLC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tall Timbers Group LLC
provider_slug: volunteerreminder-com
slug: volunteerreminder-com-domain-security
source_filename: volunteerreminder-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: volunteerreminder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 14:31:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: volunteerreminder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/volunteerreminder-com/security/volunteerreminder-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
