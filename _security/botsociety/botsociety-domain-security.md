---
api_specs:
- filename: botsociety-conversations-api-openapi.yml
  format: yaml
  label: BotSociety Conversations API
  slug: botsociety-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botsociety/openapi/botsociety-conversations-api-openapi.yml
- filename: botsociety-designs-api-openapi.yml
  format: yaml
  label: BotSociety Designs API
  slug: botsociety-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botsociety/openapi/botsociety-designs-api-openapi.yml
- filename: botsociety-messages-api-openapi.yml
  format: yaml
  label: BotSociety Messages API
  slug: botsociety-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botsociety/openapi/botsociety-messages-api-openapi.yml
- filename: botsociety-variables-api-openapi.yml
  format: yaml
  label: BotSociety Variables API
  slug: botsociety-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botsociety/openapi/botsociety-variables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: botsociety.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 18:36:13 2027 GMT
  host: botsociety.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.botsociety.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BotSociety Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BotSociety, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BotSociety
provider_slug: botsociety
slug: botsociety-domain-security
source_filename: botsociety-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: botsociety.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:36:13 2027 GMT\n  hsts: false\n- host: app.botsociety.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: botsociety.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/botsociety/security/botsociety-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Chatbots
- Conversational AI
- Voice Assistant
- Bot Design
- Prototyping
- Developer Tools
---
