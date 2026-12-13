---
api_specs:
- filename: tradeit-app-brokerageconnection-api-openapi.yml
  format: yaml
  label: Trade It Brokerage Connection API
  slug: tradeit-app-brokerageconnection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-brokerageconnection-api-openapi.yml
- filename: tradeit-app-partner-api-openapi.yml
  format: yaml
  label: Trade It Partner API
  slug: tradeit-app-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-partner-api-openapi.yml
- filename: tradeit-app-tool-api-openapi.yml
  format: yaml
  label: Trade It Tool API
  slug: tradeit-app-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-tool-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tradeit.app
  spf: true
hosts:
- cert_expires: Feb 16 03:35:38 2027 GMT
  host: tradeit.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trade It Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trade It, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trade It
provider_slug: tradeit-app
slug: tradeit-app-domain-security
source_filename: tradeit-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradeit.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 03:35:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tradeit.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradeit-app/security/tradeit-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Brokerage API
- Trading SDK
- AI Integration
- Embedded trading
- Discord Bot
- ChatGPT integration
- iOS App
---
