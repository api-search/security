---
api_specs:
- filename: samora-ai-calls-api-openapi.yml
  format: yaml
  label: Samora AI Calls API
  slug: samora-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samora-ai/openapi/samora-ai-calls-api-openapi.yml
- filename: samora-ai-campaigns-api-openapi.yml
  format: yaml
  label: Samora AI Campaigns API
  slug: samora-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samora-ai/openapi/samora-ai-campaigns-api-openapi.yml
- filename: samora-ai-webhooks-api-openapi.yml
  format: yaml
  label: Samora AI Webhooks API
  slug: samora-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samora-ai/openapi/samora-ai-webhooks-api-openapi.yml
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
  domain: samora.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 11 00:23:28 2027 GMT
  host: samora.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 11:32:02 2027 GMT
  host: docs.samora.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: api.samora.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Samora AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Samora AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Samora AI
provider_slug: samora-ai
slug: samora-ai-domain-security
source_filename: samora-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: samora.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 00:23:28 2027 GMT\n  hsts: false\n- host: docs.samora.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 11:32:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.samora.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: samora.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/samora-ai/security/samora-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Voice Agents
- Conversational AI
- Voice AI
- Telephony
- Customer Communication
- Contact Center
- Campaigns
- Webhook
---
