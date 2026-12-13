---
api_specs:
- filename: rubiconnect-campaigns-api-openapi.yml
  format: yaml
  label: RubiConnect Campaigns API
  slug: rubiconnect-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-campaigns-api-openapi.yml
- filename: rubiconnect-capabilities-api-openapi.yml
  format: yaml
  label: RubiConnect Capabilities API
  slug: rubiconnect-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-capabilities-api-openapi.yml
- filename: rubiconnect-messages-api-openapi.yml
  format: yaml
  label: RubiConnect Messages API
  slug: rubiconnect-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-messages-api-openapi.yml
- filename: rubiconnect-webhooks-api-openapi.yml
  format: yaml
  label: RubiConnect Webhooks API
  slug: rubiconnect-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-webhooks-api-openapi.yml
- filename: rubiconnect-flows-api-openapi.yml
  format: yaml
  label: RubiConnect Flows API
  slug: rubiconnect-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubiconnect/openapi/rubiconnect-flows-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: rubiconnect.com
  spf: true
hosts:
- cert_expires: Feb 24 11:15:16 2027 GMT
  host: www.rubiconnect.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 24 11:15:16 2027 GMT
  host: console.rubiconnect.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RubiConnect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RubiConnect, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RubiConnect
provider_slug: rubiconnect
slug: rubiconnect-domain-security
source_filename: rubiconnect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rubiconnect.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:15:16 2027 GMT\n  hsts: false\n- host: console.rubiconnect.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:15:16 2027 GMT\n  hsts: false\ndomains:\n- domain: rubiconnect.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rubiconnect/security/rubiconnect-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- CPaaS
- Communications APIs
- Business Messaging
- RCS
- WhatsApp Business
- SMS
- Marketing & Campaigns
- Conversational AI
- MCP
- AI Agents
---
