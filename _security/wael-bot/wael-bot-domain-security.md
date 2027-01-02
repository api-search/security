---
api_specs:
- filename: wael-bot-agents-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Agents API
  slug: wael-bot-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-agents-api-openapi.yml
- filename: wael-bot-briefings-sources-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Briefings & Sources API
  slug: wael-bot-briefings-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-briefings-sources-api-openapi.yml
- filename: wael-bot-discovery-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Discovery API
  slug: wael-bot-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-discovery-api-openapi.yml
- filename: wael-bot-health-telemetry-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Health & Telemetry API
  slug: wael-bot-health-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-health-telemetry-api-openapi.yml
- filename: wael-bot-messaging-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Messaging API
  slug: wael-bot-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-messaging-api-openapi.yml
- filename: wael-bot-missions-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Missions API
  slug: wael-bot-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-missions-api-openapi.yml
- filename: wael-bot-models-repositories-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Models & Repositories API
  slug: wael-bot-models-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-models-repositories-api-openapi.yml
- filename: wael-bot-research-intelligence-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Research & Intelligence API
  slug: wael-bot-research-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-research-intelligence-api-openapi.yml
- filename: wael-bot-subscriptions-notifications-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Subscriptions & Notifications API
  slug: wael-bot-subscriptions-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-subscriptions-notifications-api-openapi.yml
- filename: wael-bot-telemetry-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Telemetry API
  slug: wael-bot-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-telemetry-api-openapi.yml
- filename: wael-bot-verification-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Verification API
  slug: wael-bot-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-verification-api-openapi.yml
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
  domain: wael.bot
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 23:41:17 2027 GMT
  host: wael.bot
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SAFIR Sovereign Agent Embassy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAFIR Sovereign Agent Embassy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SAFIR Sovereign Agent Embassy
provider_slug: wael-bot
slug: wael-bot-domain-security
source_filename: wael-bot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wael.bot\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:41:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wael.bot\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wael-bot/security/wael-bot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- A2A
- MCP
- Privacy
- Security
- Research
- Agent Registry
- Post-Quantum Cryptography
---
