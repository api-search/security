---
api_specs:
- filename: senders-ai-campaigns-api-openapi.yml
  format: yaml
  label: Senders.ai Campaigns API
  slug: senders-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-campaigns-api-openapi.yml
- filename: senders-ai-leads-api-openapi.yml
  format: yaml
  label: Senders.ai Leads API
  slug: senders-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-leads-api-openapi.yml
- filename: senders-ai-mailboxes-api-openapi.yml
  format: yaml
  label: Senders.ai Mailboxes API
  slug: senders-ai-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-mailboxes-api-openapi.yml
- filename: senders-ai-prospecting-api-openapi.yml
  format: yaml
  label: Senders.ai Prospecting API
  slug: senders-ai-prospecting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-prospecting-api-openapi.yml
- filename: senders-ai-prospects-api-openapi.yml
  format: yaml
  label: Senders.ai Prospects API
  slug: senders-ai-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-prospects-api-openapi.yml
- filename: senders-ai-replies-api-openapi.yml
  format: yaml
  label: Senders.ai Replies API
  slug: senders-ai-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-replies-api-openapi.yml
- filename: senders-ai-suppression-api-openapi.yml
  format: yaml
  label: Senders.ai Suppression API
  slug: senders-ai-suppression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-suppression-api-openapi.yml
- filename: senders-ai-webhooks-api-openapi.yml
  format: yaml
  label: Senders.ai Webhooks API
  slug: senders-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senders-ai/openapi/senders-ai-webhooks-api-openapi.yml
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
  domain: senders.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 18:43:34 2027 GMT
  host: senders.ai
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
- cert_expires: Feb  6 18:43:34 2027 GMT
  host: mcp.senders.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Senders.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Senders.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Senders.ai
provider_slug: senders-ai
slug: senders-ai-domain-security
source_filename: senders-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: senders.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 18:43:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.senders.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 18:43:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: senders.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/senders-ai/security/senders-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketing
- Artificial Intelligence
- Data
- Software-as-a-Service
- Go-To-Market
---
