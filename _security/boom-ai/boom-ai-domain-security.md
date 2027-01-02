---
api_specs:
- filename: boom-ai-cdp-custom-objects-api-openapi.yml
  format: yaml
  label: Boom Ai CDP Custom Objects API
  slug: boom-ai-cdp-custom-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-cdp-custom-objects-api-openapi.yml
- filename: boom-ai-cdp-events-api-openapi.yml
  format: yaml
  label: Boom Ai CDP Events API
  slug: boom-ai-cdp-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-cdp-events-api-openapi.yml
- filename: boom-ai-cdp-people-api-openapi.yml
  format: yaml
  label: Boom Ai CDP People API
  slug: boom-ai-cdp-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-cdp-people-api-openapi.yml
- filename: boom-ai-cdp-relationships-api-openapi.yml
  format: yaml
  label: Boom Ai CDP Relationships API
  slug: boom-ai-cdp-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-cdp-relationships-api-openapi.yml
- filename: boom-ai-cdp-sources-api-openapi.yml
  format: yaml
  label: Boom Ai CDP Sources API
  slug: boom-ai-cdp-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-cdp-sources-api-openapi.yml
- filename: boom-ai-http-credentials-api-openapi.yml
  format: yaml
  label: Boom Ai HTTP credentials API
  slug: boom-ai-http-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-http-credentials-api-openapi.yml
- filename: boom-ai-initiatives-api-openapi.yml
  format: yaml
  label: Boom Ai Initiatives API
  slug: boom-ai-initiatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-initiatives-api-openapi.yml
- filename: boom-ai-journeys-api-openapi.yml
  format: yaml
  label: Boom Ai Journeys API
  slug: boom-ai-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-journeys-api-openapi.yml
- filename: boom-ai-segments-api-openapi.yml
  format: yaml
  label: Boom Ai Segments API
  slug: boom-ai-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-segments-api-openapi.yml
- filename: boom-ai-whatsapp-templates-api-openapi.yml
  format: yaml
  label: Boom Ai WhatsApp templates API
  slug: boom-ai-whatsapp-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-whatsapp-templates-api-openapi.yml
- filename: boom-ai-environments-api-openapi.yml
  format: yaml
  label: Boom Ai Environments API
  slug: boom-ai-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-environments-api-openapi.yml
- filename: boom-ai-cdp-sensitive-fields-api-openapi.yml
  format: yaml
  label: Boom Ai CDP Sensitive fields API
  slug: boom-ai-cdp-sensitive-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-cdp-sensitive-fields-api-openapi.yml
- filename: boom-ai-email-templates-api-openapi.yml
  format: yaml
  label: Boom Ai Email templates API
  slug: boom-ai-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-email-templates-api-openapi.yml
- filename: boom-ai-lead-capture-api-openapi.yml
  format: yaml
  label: Boom Ai Lead Capture API
  slug: boom-ai-lead-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-lead-capture-api-openapi.yml
- filename: boom-ai-message-logs-api-openapi.yml
  format: yaml
  label: Boom Ai Message logs API
  slug: boom-ai-message-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boom-ai/openapi/boom-ai-message-logs-api-openapi.yml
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
  domain: useboom.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 25 11:16:11 2027 GMT
  host: www.useboom.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 08:29:41 2027 GMT
  host: docs.useboom.ai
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
- cert_expires: Jan 25 07:15:04 2027 GMT
  host: dev.useboom.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Boom Ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boom Ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Boom Ai
provider_slug: boom-ai
slug: boom-ai-domain-security
source_filename: boom-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.useboom.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 11:16:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.useboom.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 08:29:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.useboom.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:15:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: useboom.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boom-ai/security/boom-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Customer Engagement
- Customer Data Platform
- Messaging
- WhatsApp
- SMS
- Marketing Automation
- E-Commerce
- Agents
- MCP
- A2A
---
