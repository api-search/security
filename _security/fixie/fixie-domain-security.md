---
api_specs:
- filename: fixie-accounts-api-openapi.yml
  format: yaml
  label: Fixie Accounts API
  slug: fixie-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-accounts-api-openapi.yml
- filename: fixie-agents-api-openapi.yml
  format: yaml
  label: Fixie Agents API
  slug: fixie-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-agents-api-openapi.yml
- filename: fixie-api-keys-api-openapi.yml
  format: yaml
  label: Fixie API Keys API
  slug: fixie-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-api-keys-api-openapi.yml
- filename: fixie-call-throttles-api-openapi.yml
  format: yaml
  label: Fixie Call Throttles API
  slug: fixie-call-throttles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-call-throttles-api-openapi.yml
- filename: fixie-calls-api-openapi.yml
  format: yaml
  label: Fixie Calls API
  slug: fixie-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-calls-api-openapi.yml
- filename: fixie-corpora-api-openapi.yml
  format: yaml
  label: Fixie Corpora API
  slug: fixie-corpora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-corpora-api-openapi.yml
- filename: fixie-deleted-calls-api-openapi.yml
  format: yaml
  label: Fixie Deleted Calls API
  slug: fixie-deleted-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-deleted-calls-api-openapi.yml
- filename: fixie-models-api-openapi.yml
  format: yaml
  label: Fixie Models API
  slug: fixie-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-models-api-openapi.yml
- filename: fixie-schema-api-openapi.yml
  format: yaml
  label: Fixie Schema API
  slug: fixie-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-schema-api-openapi.yml
- filename: fixie-sip-api-openapi.yml
  format: yaml
  label: Fixie Sip API
  slug: fixie-sip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-sip-api-openapi.yml
- filename: fixie-telephony-configs-api-openapi.yml
  format: yaml
  label: Fixie Telephony Configs API
  slug: fixie-telephony-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-telephony-configs-api-openapi.yml
- filename: fixie-tools-api-openapi.yml
  format: yaml
  label: Fixie Tools API
  slug: fixie-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-tools-api-openapi.yml
- filename: fixie-voices-api-openapi.yml
  format: yaml
  label: Fixie Voices API
  slug: fixie-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-voices-api-openapi.yml
- filename: fixie-webhooks-api-openapi.yml
  format: yaml
  label: Fixie Webhooks API
  slug: fixie-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixie/openapi/fixie-webhooks-api-openapi.yml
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
  domain: ultravox.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 20:27:15 2027 GMT
  host: ultravox.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 19:28:40 2027 GMT
  host: docs.ultravox.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 19:02:10 2027 GMT
  host: api.ultravox.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fixie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fixie, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fixie
provider_slug: fixie
slug: fixie-domain-security
source_filename: fixie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ultravox.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:27:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ultravox.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:28:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ultravox.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:02:10 2027 GMT\n  hsts: false\ndomains:\n- domain: ultravox.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fixie/security/fixie-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Voice AI
- Conversational AI
- Real-Time
- Speech
- Agents
- Telephony
- Machine Learning
- SIP
- Webhook
---
