---
api_specs:
- filename: albato-automations-api-openapi.yml
  format: yaml
  label: Albato Automations API
  slug: albato-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albato/openapi/albato-automations-api-openapi.yml
- filename: albato-connectors-api-openapi.yml
  format: yaml
  label: Albato Connectors API
  slug: albato-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albato/openapi/albato-connectors-api-openapi.yml
- filename: albato-executions-api-openapi.yml
  format: yaml
  label: Albato Executions API
  slug: albato-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albato/openapi/albato-executions-api-openapi.yml
- filename: albato-teams-api-openapi.yml
  format: yaml
  label: Albato Teams API
  slug: albato-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albato/openapi/albato-teams-api-openapi.yml
- filename: albato-templates-api-openapi.yml
  format: yaml
  label: Albato Templates API
  slug: albato-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albato/openapi/albato-templates-api-openapi.yml
- filename: albato-users-api-openapi.yml
  format: yaml
  label: Albato Users API
  slug: albato-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albato/openapi/albato-users-api-openapi.yml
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
  domain: albato.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: May  8 23:59:59 2027 GMT
  host: albato.com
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
name: Albato Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Albato, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Albato
provider_slug: albato
slug: albato-domain-security
source_filename: albato-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: albato.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: albato.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/albato/security/albato-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- No-Code Automation
- Workflow Automation
- Embedded iPaaS
- App Integration
- Integration
- Webhook
- White Label
---
