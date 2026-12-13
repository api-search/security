---
api_specs:
- filename: pondchat-com-health-api-openapi.yml
  format: yaml
  label: Pondchat Health API
  slug: pondchat-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pondchat-com/openapi/pondchat-com-health-api-openapi.yml
- filename: pondchat-com-room-api-openapi.yml
  format: yaml
  label: Pondchat Room API
  slug: pondchat-com-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pondchat-com/openapi/pondchat-com-room-api-openapi.yml
- filename: pondchat-com-telegram-api-openapi.yml
  format: yaml
  label: Pondchat Telegram API
  slug: pondchat-com-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pondchat-com/openapi/pondchat-com-telegram-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: pondchat.com
  spf: true
hosts:
- cert_expires: Jan  9 14:02:46 2027 GMT
  host: pondchat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pondchat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pondchat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Pondchat
provider_slug: pondchat-com
slug: pondchat-com-domain-security
source_filename: pondchat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pondchat.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 14:02:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pondchat.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pondchat-com/security/pondchat-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Chat
- Privacy
- P2P
- Video
---
