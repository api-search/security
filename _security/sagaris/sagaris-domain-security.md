---
api_specs:
- filename: sagaris-activities-api-openapi.yml
  format: yaml
  label: SAGARIS Activities API
  slug: sagaris-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-activities-api-openapi.yml
- filename: sagaris-calls-api-openapi.yml
  format: yaml
  label: SAGARIS Calls API
  slug: sagaris-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-calls-api-openapi.yml
- filename: sagaris-contacts-api-openapi.yml
  format: yaml
  label: SAGARIS Contacts API
  slug: sagaris-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-contacts-api-openapi.yml
- filename: sagaris-deals-api-openapi.yml
  format: yaml
  label: SAGARIS Deals API
  slug: sagaris-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-deals-api-openapi.yml
- filename: sagaris-sequences-api-openapi.yml
  format: yaml
  label: SAGARIS Sequences API
  slug: sagaris-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-sequences-api-openapi.yml
- filename: sagaris-social-checklist-api-openapi.yml
  format: yaml
  label: SAGARIS Social checklist API
  slug: sagaris-social-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-social-checklist-api-openapi.yml
- filename: sagaris-suppression-api-openapi.yml
  format: yaml
  label: SAGARIS Suppression API
  slug: sagaris-suppression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-suppression-api-openapi.yml
- filename: sagaris-linked-in-api-openapi.yml
  format: yaml
  label: SAGARIS Linked In API
  slug: sagaris-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-linked-in-api-openapi.yml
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
  domain: sagaris.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 11:25:12 2027 GMT
  host: www.sagaris.ai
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
name: SAGARIS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAGARIS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SAGARIS
provider_slug: sagaris
slug: sagaris-domain-security
source_filename: sagaris-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sagaris.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 11:25:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sagaris.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sagaris/security/sagaris-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Sales
- Revenue Operations
- MCP
- AI Agents
---
