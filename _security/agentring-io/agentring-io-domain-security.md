---
api_specs:
- filename: agentring-io-calls-api-openapi.yml
  format: yaml
  label: agentring Calls API
  slug: agentring-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-calls-api-openapi.yml
- filename: agentring-io-devices-api-openapi.yml
  format: yaml
  label: agentring Devices API
  slug: agentring-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-devices-api-openapi.yml
- filename: agentring-io-events-api-openapi.yml
  format: yaml
  label: agentring Events API
  slug: agentring-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-events-api-openapi.yml
- filename: agentring-io-messages-api-openapi.yml
  format: yaml
  label: agentring Messages API
  slug: agentring-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-messages-api-openapi.yml
- filename: agentring-io-pairing-api-openapi.yml
  format: yaml
  label: agentring Pairing API
  slug: agentring-io-pairing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-pairing-api-openapi.yml
- filename: agentring-io-system-api-openapi.yml
  format: yaml
  label: agentring System API
  slug: agentring-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentring.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 11:36:21 2027 GMT
  host: agentring.io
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
name: agentring Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for agentring, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: agentring
provider_slug: agentring-io
slug: agentring-io-domain-security
source_filename: agentring-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentring.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 11:36:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: agentring.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentring-io/security/agentring-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- MCP
- Voice AI
- Notification
- Phone Calls
- VoIP
- Open Source
- Developer Tools
---
