---
api_specs:
- filename: talktohumans-app-activity-api-openapi.yml
  format: yaml
  label: TalkToHumans Activity API
  slug: talktohumans-app-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-activity-api-openapi.yml
- filename: talktohumans-app-agents-api-openapi.yml
  format: yaml
  label: TalkToHumans Agents API
  slug: talktohumans-app-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-agents-api-openapi.yml
- filename: talktohumans-app-content-api-openapi.yml
  format: yaml
  label: TalkToHumans Content API
  slug: talktohumans-app-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-content-api-openapi.yml
- filename: talktohumans-app-custom-fields-api-openapi.yml
  format: yaml
  label: TalkToHumans Custom fields API
  slug: talktohumans-app-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-custom-fields-api-openapi.yml
- filename: talktohumans-app-enrich-api-openapi.yml
  format: yaml
  label: TalkToHumans Enrich API
  slug: talktohumans-app-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-enrich-api-openapi.yml
- filename: talktohumans-app-organization-api-openapi.yml
  format: yaml
  label: TalkToHumans Organization API
  slug: talktohumans-app-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-organization-api-openapi.yml
- filename: talktohumans-app-sequences-api-openapi.yml
  format: yaml
  label: TalkToHumans Sequences API
  slug: talktohumans-app-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-sequences-api-openapi.yml
- filename: talktohumans-app-tags-api-openapi.yml
  format: yaml
  label: TalkToHumans Tags API
  slug: talktohumans-app-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-tags-api-openapi.yml
- filename: talktohumans-app-templates-api-openapi.yml
  format: yaml
  label: TalkToHumans Templates API
  slug: talktohumans-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-templates-api-openapi.yml
- filename: talktohumans-app-views-api-openapi.yml
  format: yaml
  label: TalkToHumans Views API
  slug: talktohumans-app-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-views-api-openapi.yml
- filename: talktohumans-app-linked-in-api-openapi.yml
  format: yaml
  label: TalkToHumans Linked In API
  slug: talktohumans-app-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talktohumans-app/openapi/talktohumans-app-linked-in-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: talktohumans.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 18:02:54 2027 GMT
  host: talktohumans.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 22:44:07 2027 GMT
  host: www.talktohumans.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: api.talktohumans.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TalkToHumans Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TalkToHumans, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TalkToHumans
provider_slug: talktohumans-app
slug: talktohumans-app-domain-security
source_filename: talktohumans-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: talktohumans.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:02:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.talktohumans.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 22:44:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.talktohumans.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: talktohumans.app\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/talktohumans-app/security/talktohumans-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- LinkedIn
- MCP
- Automation
---
