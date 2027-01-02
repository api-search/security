---
api_specs:
- filename: rye-dev-a2a-api-openapi.yml
  format: yaml
  label: Cameron Rye A2a API
  slug: rye-dev-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-a2a-api-openapi.yml
- filename: rye-dev-agent-observatory-api-openapi.yml
  format: yaml
  label: Cameron Rye Agent Observatory API
  slug: rye-dev-agent-observatory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-agent-observatory-api-openapi.yml
- filename: rye-dev-contact-api-openapi.yml
  format: yaml
  label: Cameron Rye Contact API
  slug: rye-dev-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-contact-api-openapi.yml
- filename: rye-dev-health-api-openapi.yml
  format: yaml
  label: Cameron Rye Health API
  slug: rye-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-health-api-openapi.yml
- filename: rye-dev-mcp-api-openapi.yml
  format: yaml
  label: Cameron Rye MCP API
  slug: rye-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-mcp-api-openapi.yml
- filename: rye-dev-mentions-api-openapi.yml
  format: yaml
  label: Cameron Rye Mentions API
  slug: rye-dev-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-mentions-api-openapi.yml
- filename: rye-dev-newsletter-api-openapi.yml
  format: yaml
  label: Cameron Rye Newsletter API
  slug: rye-dev-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-newsletter-api-openapi.yml
- filename: rye-dev-pulse-api-openapi.yml
  format: yaml
  label: Cameron Rye Pulse API
  slug: rye-dev-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-pulse-api-openapi.yml
- filename: rye-dev-reactions-api-openapi.yml
  format: yaml
  label: Cameron Rye Reactions API
  slug: rye-dev-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-reactions-api-openapi.yml
- filename: rye-dev-webmention-api-openapi.yml
  format: yaml
  label: Cameron Rye Webmention API
  slug: rye-dev-webmention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rye-dev/openapi/rye-dev-webmention-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rye.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 13:50:01 2027 GMT
  host: rye.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cameron Rye Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cameron Rye, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Cameron Rye
provider_slug: rye-dev
slug: rye-dev-domain-security
source_filename: rye-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rye.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 13:50:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rye.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rye-dev/security/rye-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Open Source
- MCP
- AI Agents
- TypeScript
- .NET
- Rust
---
