---
api_specs:
- filename: fillout-forms-api-openapi.yml
  format: yaml
  label: Fillout Forms API
  slug: fillout-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fillout/openapi/fillout-forms-api-openapi.yml
- filename: fillout-webhook-api-openapi.yml
  format: yaml
  label: Fillout Webhook API
  slug: fillout-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fillout/openapi/fillout-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fillout.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - openai
hosts:
- cert_expires: Mar  4 05:32:14 2027 GMT
  host: www.fillout.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 17:06:32 2027 GMT
  host: api.fillout.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fillout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fillout, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fillout
provider_slug: fillout
slug: fillout-domain-security
source_filename: fillout-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fillout.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 05:32:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.fillout.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 17:06:32 2027 GMT\n  hsts: null\ndomains:\n- domain: fillout.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fillout/security/fillout-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Forms
- Surveys
- No-Code
- Airtable
- Notion
- Salesforce
- HubSpot
- Workflows
---
