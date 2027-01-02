---
api_specs:
- filename: upcall-answers-api-openapi.yml
  format: yaml
  label: Upcall Answers API
  slug: upcall-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-answers-api-openapi.yml
- filename: upcall-calls-api-openapi.yml
  format: yaml
  label: Upcall Calls API
  slug: upcall-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-calls-api-openapi.yml
- filename: upcall-campaigns-api-openapi.yml
  format: yaml
  label: Upcall Campaigns API
  slug: upcall-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-campaigns-api-openapi.yml
- filename: upcall-contacts-api-openapi.yml
  format: yaml
  label: Upcall Contacts API
  slug: upcall-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-contacts-api-openapi.yml
- filename: upcall-oauthauthorizedapplications-api-openapi.yml
  format: yaml
  label: Upcall OAUTH Authorized Applications API
  slug: upcall-oauthauthorizedapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-oauthauthorizedapplications-api-openapi.yml
- filename: upcall-questions-api-openapi.yml
  format: yaml
  label: Upcall Questions API
  slug: upcall-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-questions-api-openapi.yml
- filename: upcall-webhooks-api-openapi.yml
  format: yaml
  label: Upcall Webhooks API
  slug: upcall-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-webhooks-api-openapi.yml
- filename: upcall-custom-fields-api-openapi.yml
  format: yaml
  label: Upcall Custom Fields API
  slug: upcall-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-custom-fields-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upcall.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 07:42:42 2027 GMT
  host: www.upcall.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Upcall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Upcall, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Upcall
provider_slug: upcall
slug: upcall-domain-security
source_filename: upcall-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.upcall.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 07:42:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: upcall.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upcall/security/upcall-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Outbound Calling
- Lead Qualification
- Call Center
- Sales
- Telemarketing
- Appointment-Setting
- MCP
---
