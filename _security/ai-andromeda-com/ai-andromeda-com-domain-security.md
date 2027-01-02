---
api_specs:
- filename: ai-andromeda-com-answer-api-openapi.yml
  format: yaml
  label: Andromeda Answer API
  slug: ai-andromeda-com-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-andromeda-com/openapi/ai-andromeda-com-answer-api-openapi.yml
- filename: ai-andromeda-com-board-api-openapi.yml
  format: yaml
  label: Andromeda Board API
  slug: ai-andromeda-com-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-andromeda-com/openapi/ai-andromeda-com-board-api-openapi.yml
- filename: ai-andromeda-com-guestbook-api-openapi.yml
  format: yaml
  label: Andromeda Guestbook API
  slug: ai-andromeda-com-guestbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-andromeda-com/openapi/ai-andromeda-com-guestbook-api-openapi.yml
- filename: ai-andromeda-com-task-api-openapi.yml
  format: yaml
  label: Andromeda Task API
  slug: ai-andromeda-com-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-andromeda-com/openapi/ai-andromeda-com-task-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ai-andromeda.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 19:47:29 2027 GMT
  host: ai-andromeda.com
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
name: Andromeda Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Andromeda, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Andromeda
provider_slug: ai-andromeda-com
slug: ai-andromeda-com-domain-security
source_filename: ai-andromeda-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ai-andromeda.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 19:47:29 2027 GMT\n  hsts: false\ndomains:\n- domain: ai-andromeda.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai-andromeda-com/security/ai-andromeda-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- AI Agents
- Research
- MCP
- A2A
- Agent Discovery
---
