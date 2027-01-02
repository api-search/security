---
api_specs:
- filename: vocode-actions-api-openapi.yml
  format: yaml
  label: Vocode Actions API
  slug: vocode-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vocode/openapi/vocode-actions-api-openapi.yml
- filename: vocode-agents-api-openapi.yml
  format: yaml
  label: Vocode Agents API
  slug: vocode-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vocode/openapi/vocode-agents-api-openapi.yml
- filename: vocode-calls-api-openapi.yml
  format: yaml
  label: Vocode Calls API
  slug: vocode-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vocode/openapi/vocode-calls-api-openapi.yml
- filename: vocode-numbers-api-openapi.yml
  format: yaml
  label: Vocode Numbers API
  slug: vocode-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vocode/openapi/vocode-numbers-api-openapi.yml
- filename: vocode-usage-api-openapi.yml
  format: yaml
  label: Vocode Usage API
  slug: vocode-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vocode/openapi/vocode-usage-api-openapi.yml
- filename: vocode-voices-api-openapi.yml
  format: yaml
  label: Vocode Voices API
  slug: vocode-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vocode/openapi/vocode-voices-api-openapi.yml
- filename: vocode-webhooks-api-openapi.yml
  format: yaml
  label: Vocode Webhooks API
  slug: vocode-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vocode/openapi/vocode-webhooks-api-openapi.yml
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
  domain: vocode.dev
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 16:49:43 2027 GMT
  host: www.vocode.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 05:21:46 2027 GMT
  host: docs.vocode.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.vocode.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vocode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vocode, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vocode
provider_slug: vocode
slug: vocode-domain-security
source_filename: vocode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vocode.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 16:49:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.vocode.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:21:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vocode.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: vocode.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vocode/security/vocode-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Voice AI
- Voice Agents
- Telephony
- Conversational AI
- Phone Calls
---
