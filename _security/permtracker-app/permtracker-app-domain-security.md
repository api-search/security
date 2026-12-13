---
api_specs:
- filename: permtracker-app-account-api-openapi.yml
  format: yaml
  label: PERM Tracker Account API
  slug: permtracker-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-account-api-openapi.yml
- filename: permtracker-app-cases-api-openapi.yml
  format: yaml
  label: PERM Tracker Cases API
  slug: permtracker-app-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-cases-api-openapi.yml
- filename: permtracker-app-employers-law-firms-and-occupations-api-openapi.yml
  format: yaml
  label: PERM Tracker Employers, law firms and occupations API
  slug: permtracker-app-employers-law-firms-and-occupations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-employers-law-firms-and-occupations-api-openapi.yml
- filename: permtracker-app-exports-api-openapi.yml
  format: yaml
  label: PERM Tracker Exports API
  slug: permtracker-app-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-exports-api-openapi.yml
- filename: permtracker-app-lookups-api-openapi.yml
  format: yaml
  label: PERM Tracker Lookups API
  slug: permtracker-app-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-lookups-api-openapi.yml
- filename: permtracker-app-timing-api-openapi.yml
  format: yaml
  label: PERM Tracker Timing API
  slug: permtracker-app-timing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-timing-api-openapi.yml
- filename: permtracker-app-visa-bulletin-api-openapi.yml
  format: yaml
  label: PERM Tracker Visa bulletin API
  slug: permtracker-app-visa-bulletin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-visa-bulletin-api-openapi.yml
- filename: permtracker-app-webhooks-api-openapi.yml
  format: yaml
  label: PERM Tracker Webhooks API
  slug: permtracker-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permtracker-app/openapi/permtracker-app-webhooks-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: permtracker.app
  spf: true
hosts:
- cert_expires: Dec 27 14:15:36 2026 GMT
  host: permtracker.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PERM Tracker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PERM Tracker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PERM Tracker
provider_slug: permtracker-app
slug: permtracker-app-domain-security
source_filename: permtracker-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: permtracker.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 14:15:36 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: permtracker.app\n  dnssec: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/permtracker-app/security/permtracker-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Immigration
- Tools
- Free
- Data
---
