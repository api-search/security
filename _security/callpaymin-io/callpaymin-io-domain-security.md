---
api_specs:
- filename: callpaymin-io-ai-summaries-api-openapi.yml
  format: yaml
  label: CallPayMin AI Summaries API
  slug: callpaymin-io-ai-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-ai-summaries-api-openapi.yml
- filename: callpaymin-io-calls-api-openapi.yml
  format: yaml
  label: CallPayMin Calls API
  slug: callpaymin-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-calls-api-openapi.yml
- filename: callpaymin-io-chats-api-openapi.yml
  format: yaml
  label: CallPayMin Chats API
  slug: callpaymin-io-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-chats-api-openapi.yml
- filename: callpaymin-io-experts-api-openapi.yml
  format: yaml
  label: CallPayMin Experts API
  slug: callpaymin-io-experts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-experts-api-openapi.yml
- filename: callpaymin-io-health-api-openapi.yml
  format: yaml
  label: CallPayMin Health API
  slug: callpaymin-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-health-api-openapi.yml
- filename: callpaymin-io-jobs-api-openapi.yml
  format: yaml
  label: CallPayMin Jobs API
  slug: callpaymin-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-jobs-api-openapi.yml
- filename: callpaymin-io-meeting-rooms-api-openapi.yml
  format: yaml
  label: CallPayMin Meeting Rooms API
  slug: callpaymin-io-meeting-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-meeting-rooms-api-openapi.yml
- filename: callpaymin-io-organization-api-openapi.yml
  format: yaml
  label: CallPayMin Organization API
  slug: callpaymin-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-organization-api-openapi.yml
- filename: callpaymin-io-recording-api-openapi.yml
  format: yaml
  label: CallPayMin Recording API
  slug: callpaymin-io-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-recording-api-openapi.yml
- filename: callpaymin-io-summaries-api-openapi.yml
  format: yaml
  label: CallPayMin Summaries API
  slug: callpaymin-io-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-summaries-api-openapi.yml
- filename: callpaymin-io-users-api-openapi.yml
  format: yaml
  label: CallPayMin Users API
  slug: callpaymin-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-users-api-openapi.yml
- filename: callpaymin-io-webhooks-api-openapi.yml
  format: yaml
  label: CallPayMin Webhooks API
  slug: callpaymin-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-webhooks-api-openapi.yml
- filename: callpaymin-io-work-sessions-api-openapi.yml
  format: yaml
  label: CallPayMin Work Sessions API
  slug: callpaymin-io-work-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-work-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: callpaymin.io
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
- cert_expires: Feb 24 06:07:49 2027 GMT
  host: callpaymin.io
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
name: CallPayMin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CallPayMin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CallPayMin
provider_slug: callpaymin-io
slug: callpaymin-io-domain-security
source_filename: callpaymin-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: callpaymin.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 06:07:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: callpaymin.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/callpaymin-io/security/callpaymin-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Expert Marketplace
- Pay-per-minute
- Video Calls
- Voice Calls
- Paid Meetings
- Freelance Work
- Payments
---
