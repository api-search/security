---
api_specs:
- filename: callin-io-agents-api-openapi.yml
  format: yaml
  label: Callin.io Agents API
  slug: callin-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-agents-api-openapi.yml
- filename: callin-io-campaigns-api-openapi.yml
  format: yaml
  label: Callin.io Campaigns API
  slug: callin-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-campaigns-api-openapi.yml
- filename: callin-io-contacts-api-openapi.yml
  format: yaml
  label: Callin.io Contacts API
  slug: callin-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-contacts-api-openapi.yml
- filename: callin-io-conversations-api-openapi.yml
  format: yaml
  label: Callin.io Conversations API
  slug: callin-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-conversations-api-openapi.yml
- filename: callin-io-health-api-openapi.yml
  format: yaml
  label: Callin.io Health API
  slug: callin-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-health-api-openapi.yml
- filename: callin-io-identity-api-openapi.yml
  format: yaml
  label: Callin.io Identity API
  slug: callin-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-identity-api-openapi.yml
- filename: callin-io-knowledge-base-api-openapi.yml
  format: yaml
  label: Callin.io Knowledge Base API
  slug: callin-io-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-knowledge-base-api-openapi.yml
- filename: callin-io-whatsapp-agents-api-openapi.yml
  format: yaml
  label: Callin.io WhatsApp Agents API
  slug: callin-io-whatsapp-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-whatsapp-agents-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: callin.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 22:00:42 2027 GMT
  host: callin.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Callin.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Callin.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Callin.io
provider_slug: callin-io
slug: callin-io-domain-security
source_filename: callin-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: callin.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 22:00:42 2027 GMT\n  hsts: false\ndomains:\n- domain: callin.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/callin-io/security/callin-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Voice Agents
- Voice AI
- Telephony
- Phone Calls
- White Label
- Conversational AI
- MCP
---
