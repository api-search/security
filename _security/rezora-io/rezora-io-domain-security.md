---
api_specs:
- filename: rezora-io-agents-api-openapi.yml
  format: yaml
  label: Rezora IO Agents API
  slug: rezora-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-agents-api-openapi.yml
- filename: rezora-io-appointments-calls-api-openapi.yml
  format: yaml
  label: Rezora IO Appointments & Calls API
  slug: rezora-io-appointments-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-appointments-calls-api-openapi.yml
- filename: rezora-io-billing-credits-api-openapi.yml
  format: yaml
  label: Rezora IO Billing & Credits API
  slug: rezora-io-billing-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-billing-credits-api-openapi.yml
- filename: rezora-io-campaigns-api-openapi.yml
  format: yaml
  label: Rezora IO Campaigns API
  slug: rezora-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-campaigns-api-openapi.yml
- filename: rezora-io-contacts-api-openapi.yml
  format: yaml
  label: Rezora IO Contacts API
  slug: rezora-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-contacts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rezora.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: rezora.io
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
name: Rezora IO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rezora IO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rezora IO
provider_slug: rezora-io
slug: rezora-io-domain-security
source_filename: rezora-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rezora.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rezora.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rezora-io/security/rezora-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Voice Agents
- Real Estate
- Home Services
- Lead Qualification
- Appointment Scheduling
- Outbound Calling
- Y Combinator
---
