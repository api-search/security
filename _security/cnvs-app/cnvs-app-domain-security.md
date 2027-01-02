---
api_specs:
- filename: cnvs-app-ai-facing-api-openapi.yml
  format: yaml
  label: cnvs.app AI Facing API
  slug: cnvs-app-ai-facing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-ai-facing-api-openapi.yml
- filename: cnvs-app-boards-api-openapi.yml
  format: yaml
  label: cnvs.app Boards API
  slug: cnvs-app-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-boards-api-openapi.yml
- filename: cnvs-app-discovery-api-openapi.yml
  format: yaml
  label: cnvs.app Discovery API
  slug: cnvs-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-discovery-api-openapi.yml
- filename: cnvs-app-items-api-openapi.yml
  format: yaml
  label: cnvs.app Items API
  slug: cnvs-app-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-items-api-openapi.yml
- filename: cnvs-app-kanban-api-openapi.yml
  format: yaml
  label: cnvs.app Kanban API
  slug: cnvs-app-kanban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-kanban-api-openapi.yml
- filename: cnvs-app-reads-api-openapi.yml
  format: yaml
  label: cnvs.app Reads API
  slug: cnvs-app-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-reads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cnvs.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 08:53:49 2027 GMT
  host: cnvs.app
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
name: cnvs.app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for cnvs.app, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: cnvs.app
provider_slug: cnvs-app
slug: cnvs-app-domain-security
source_filename: cnvs-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cnvs.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 08:53:49 2027 GMT\n  hsts: false\ndomains:\n- domain: cnvs.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cnvs-app/security/cnvs-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Whiteboard
- Collaboration
- Real-Time
- Kanban
- MCP
- AI Agents
- Diagramming
---
