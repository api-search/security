---
api_specs:
- filename: icallagent-public-api-agents-api-openapi.yml
  format: yaml
  label: iCallAgent Public API Agents API
  slug: icallagent-public-api-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icallagent-public-api/openapi/icallagent-public-api-agents-api-openapi.yml
- filename: icallagent-public-api-campaigns-api-openapi.yml
  format: yaml
  label: iCallAgent Public API Campaigns API
  slug: icallagent-public-api-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icallagent-public-api/openapi/icallagent-public-api-campaigns-api-openapi.yml
- filename: icallagent-public-api-contacts-api-openapi.yml
  format: yaml
  label: iCallAgent Public API Contacts API
  slug: icallagent-public-api-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icallagent-public-api/openapi/icallagent-public-api-contacts-api-openapi.yml
- filename: icallagent-public-api-phone-numbers-api-openapi.yml
  format: yaml
  label: iCallAgent Public API Phone Numbers API
  slug: icallagent-public-api-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icallagent-public-api/openapi/icallagent-public-api-phone-numbers-api-openapi.yml
- filename: icallagent-public-api-webhooks-api-openapi.yml
  format: yaml
  label: iCallAgent Public API Webhooks API
  slug: icallagent-public-api-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icallagent-public-api/openapi/icallagent-public-api-webhooks-api-openapi.yml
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
  domain: icallagent.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 23:02:31 2027 GMT
  host: icallagent.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:02:31 2027 GMT
  host: docs.icallagent.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 22:53:03 2027 GMT
  host: api.icallagent.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: iCallAgent Public API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iCallAgent Public API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: iCallAgent Public API
provider_slug: icallagent-public-api
slug: icallagent-public-api-domain-security
source_filename: icallagent-public-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: icallagent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:02:31 2027 GMT\n  hsts: false\n- host: docs.icallagent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:02:31 2027 GMT\n  hsts: false\n- host: api.icallagent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 22:53:03 2027 GMT\n  hsts: null\ndomains:\n- domain: icallagent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/icallagent-public-api/security/icallagent-public-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Voice AI
- voice ai assistant
- Conversational AI
- Voice Agents
- telephony / CPaaS
- contact center / CCaaS
- Outbound Calling
- speech (ASR/TTS)
- agent tools / MCP
---
