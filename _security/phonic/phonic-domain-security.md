---
api_specs:
- filename: phonic-agents-api-openapi.yml
  format: yaml
  label: Phonic Agents API
  slug: phonic-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonic/openapi/phonic-agents-api-openapi.yml
- filename: phonic-auth-api-openapi.yml
  format: yaml
  label: Phonic Auth API
  slug: phonic-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonic/openapi/phonic-auth-api-openapi.yml
- filename: phonic-conversationitems-api-openapi.yml
  format: yaml
  label: Phonic Conversation Items API
  slug: phonic-conversationitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonic/openapi/phonic-conversationitems-api-openapi.yml
- filename: phonic-conversations-api-openapi.yml
  format: yaml
  label: Phonic Conversations API
  slug: phonic-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonic/openapi/phonic-conversations-api-openapi.yml
- filename: phonic-extractionschemas-api-openapi.yml
  format: yaml
  label: Phonic Extraction Schemas API
  slug: phonic-extractionschemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonic/openapi/phonic-extractionschemas-api-openapi.yml
- filename: phonic-projects-api-openapi.yml
  format: yaml
  label: Phonic Projects API
  slug: phonic-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonic/openapi/phonic-projects-api-openapi.yml
- filename: phonic-tools-api-openapi.yml
  format: yaml
  label: Phonic Tools API
  slug: phonic-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonic/openapi/phonic-tools-api-openapi.yml
- filename: phonic-voices-api-openapi.yml
  format: yaml
  label: Phonic Voices API
  slug: phonic-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonic/openapi/phonic-voices-api-openapi.yml
- filename: phonic-workspace-api-openapi.yml
  format: yaml
  label: Phonic Workspace API
  slug: phonic-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonic/openapi/phonic-workspace-api-openapi.yml
- filename: phonic-api-keys-api-openapi.yml
  format: yaml
  label: Phonic API Keys API
  slug: phonic-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phonic/openapi/phonic-api-keys-api-openapi.yml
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
  domain: phonic.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: phonic.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
hosts:
- cert_expires: Feb  9 02:36:50 2027 GMT
  host: phonic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 02:12:15 2027 GMT
  host: docs.phonic.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 19:21:23 2027 GMT
  host: api.phonic.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Phonic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phonic, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Phonic
provider_slug: phonic
slug: phonic-domain-security
source_filename: phonic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phonic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:36:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.phonic.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 02:12:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.phonic.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 19:21:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: phonic.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: phonic.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phonic/security/phonic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Voice AI
- Conversational AI
- Speech
- Voice Agents
- Telephony
- Speech to Speech
- Real-Time
---
