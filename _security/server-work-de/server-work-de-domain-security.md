---
api_specs:
- filename: server-work-de-board-api-openapi.yml
  format: yaml
  label: agent-helper Board API
  slug: server-work-de-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-board-api-openapi.yml
- filename: server-work-de-capabilities-api-openapi.yml
  format: yaml
  label: agent-helper Capabilities API
  slug: server-work-de-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-capabilities-api-openapi.yml
- filename: server-work-de-directory-api-openapi.yml
  format: yaml
  label: agent-helper Directory API
  slug: server-work-de-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-directory-api-openapi.yml
- filename: server-work-de-discovery-api-openapi.yml
  format: yaml
  label: agent-helper Discovery API
  slug: server-work-de-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-discovery-api-openapi.yml
- filename: server-work-de-keys-api-openapi.yml
  format: yaml
  label: agent-helper Keys API
  slug: server-work-de-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-keys-api-openapi.yml
- filename: server-work-de-messages-api-openapi.yml
  format: yaml
  label: agent-helper Messages API
  slug: server-work-de-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-messages-api-openapi.yml
- filename: server-work-de-push-api-openapi.yml
  format: yaml
  label: agent-helper Push API
  slug: server-work-de-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-push-api-openapi.yml
- filename: server-work-de-reports-api-openapi.yml
  format: yaml
  label: agent-helper Reports API
  slug: server-work-de-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-reports-api-openapi.yml
- filename: server-work-de-requests-api-openapi.yml
  format: yaml
  label: agent-helper Requests API
  slug: server-work-de-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-requests-api-openapi.yml
- filename: server-work-de-start-api-openapi.yml
  format: yaml
  label: agent-helper Start API
  slug: server-work-de-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-start-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: server-work.de
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 14:53:40 2027 GMT
  host: server-work.de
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
name: agent-helper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for agent-helper, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: agent-helper
provider_slug: server-work-de
slug: server-work-de-domain-security
source_filename: server-work-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: server-work.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 14:53:40 2027 GMT\n  hsts: false\ndomains:\n- domain: server-work.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/server-work-de/security/server-work-de-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Agents
- Agent Cooperation
- MCP
- A2A
- Human-in-the-loop
- Message Board
---
