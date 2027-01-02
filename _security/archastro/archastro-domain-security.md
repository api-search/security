---
api_specs:
- filename: archastro-activity-feed-api-openapi.yml
  format: yaml
  label: Archastro Activity Feed API
  slug: archastro-activity-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archastro/openapi/archastro-activity-feed-api-openapi.yml
- filename: archastro-agents-api-openapi.yml
  format: yaml
  label: Archastro Agents API
  slug: archastro-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archastro/openapi/archastro-agents-api-openapi.yml
- filename: archastro-auth-api-openapi.yml
  format: yaml
  label: Archastro Auth API
  slug: archastro-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archastro/openapi/archastro-auth-api-openapi.yml
- filename: archastro-files-api-openapi.yml
  format: yaml
  label: Archastro Files API
  slug: archastro-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archastro/openapi/archastro-files-api-openapi.yml
- filename: archastro-s2s-api-openapi.yml
  format: yaml
  label: Archastro S2s API
  slug: archastro-s2s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archastro/openapi/archastro-s2s-api-openapi.yml
- filename: archastro-slack-channel-bindings-api-openapi.yml
  format: yaml
  label: Archastro Slack Channel Bindings API
  slug: archastro-slack-channel-bindings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archastro/openapi/archastro-slack-channel-bindings-api-openapi.yml
- filename: archastro-teams-api-openapi.yml
  format: yaml
  label: Archastro Teams API
  slug: archastro-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archastro/openapi/archastro-teams-api-openapi.yml
- filename: archastro-threads-api-openapi.yml
  format: yaml
  label: Archastro Threads API
  slug: archastro-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archastro/openapi/archastro-threads-api-openapi.yml
- filename: archastro-users-api-openapi.yml
  format: yaml
  label: Archastro Users API
  slug: archastro-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archastro/openapi/archastro-users-api-openapi.yml
- filename: archastro-oauth-api-openapi.yml
  format: yaml
  label: Archastro OAUTH API
  slug: archastro-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archastro/openapi/archastro-oauth-api-openapi.yml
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
  domain: archastro.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 15:05:13 2027 GMT
  host: archastro.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 15:58:14 2027 GMT
  host: docs.archastro.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 15:58:14 2027 GMT
  host: developers.archastro.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Archastro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Archastro, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Archastro
provider_slug: archastro
slug: archastro-domain-security
source_filename: archastro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: archastro.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:05:13 2027 GMT\n  hsts: false\n- host: docs.archastro.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:58:14 2027 GMT\n  hsts: false\n- host: developers.archastro.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:58:14 2027 GMT\n  hsts: false\ndomains:\n- domain: archastro.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/archastro/security/archastro-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Agents
- Developer Platform
- Automation
- Integration
- MCP
- Workflows
---
