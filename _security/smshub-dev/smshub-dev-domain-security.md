---
api_specs:
- filename: smshub-dev-alerts-api-openapi.yml
  format: yaml
  label: SMSHub Alerts API
  slug: smshub-dev-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-alerts-api-openapi.yml
- filename: smshub-dev-blocked-api-openapi.yml
  format: yaml
  label: SMSHub Blocked API
  slug: smshub-dev-blocked-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-blocked-api-openapi.yml
- filename: smshub-dev-conversations-api-openapi.yml
  format: yaml
  label: SMSHub Conversations API
  slug: smshub-dev-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-conversations-api-openapi.yml
- filename: smshub-dev-credits-api-openapi.yml
  format: yaml
  label: SMSHub Credits API
  slug: smshub-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-credits-api-openapi.yml
- filename: smshub-dev-groups-api-openapi.yml
  format: yaml
  label: SMSHub Groups API
  slug: smshub-dev-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-groups-api-openapi.yml
- filename: smshub-dev-invites-api-openapi.yml
  format: yaml
  label: SMSHub Invites API
  slug: smshub-dev-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-invites-api-openapi.yml
- filename: smshub-dev-lines-api-openapi.yml
  format: yaml
  label: SMSHub Lines API
  slug: smshub-dev-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-lines-api-openapi.yml
- filename: smshub-dev-messages-api-openapi.yml
  format: yaml
  label: SMSHub Messages API
  slug: smshub-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-messages-api-openapi.yml
- filename: smshub-dev-numbers-api-openapi.yml
  format: yaml
  label: SMSHub Numbers API
  slug: smshub-dev-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-numbers-api-openapi.yml
- filename: smshub-dev-redeem-api-openapi.yml
  format: yaml
  label: SMSHub Redeem API
  slug: smshub-dev-redeem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-redeem-api-openapi.yml
- filename: smshub-dev-webhooks-api-openapi.yml
  format: yaml
  label: SMSHub Webhooks API
  slug: smshub-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-webhooks-api-openapi.yml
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
  domain: smshub.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: smshub.dev
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SMSHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMSHub, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: SMSHub
provider_slug: smshub-dev
slug: smshub-dev-domain-security
source_filename: smshub-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smshub.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: smshub.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smshub-dev/security/smshub-dev-domain-security.yml
summary_line: DMARC
tags:
- Company
- SMS
- Messaging
- Phone Numbers
- Verification Codes
- Twilio
- Telnyx
- Webhooks
- AI Agents
- MCP
---
