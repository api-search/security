---
api_specs:
- filename: toolpin-dev-healthz-api-openapi.yml
  format: yaml
  label: Toolpin Healthz API
  slug: toolpin-dev-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolpin-dev/openapi/toolpin-dev-healthz-api-openapi.yml
- filename: toolpin-dev-public-api-openapi.yml
  format: yaml
  label: Toolpin Public API
  slug: toolpin-dev-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolpin-dev/openapi/toolpin-dev-public-api-openapi.yml
- filename: toolpin-dev-stats-api-openapi.yml
  format: yaml
  label: Toolpin Stats API
  slug: toolpin-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolpin-dev/openapi/toolpin-dev-stats-api-openapi.yml
- filename: toolpin-dev-status-api-openapi.yml
  format: yaml
  label: Toolpin Status API
  slug: toolpin-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolpin-dev/openapi/toolpin-dev-status-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: toolpin.dev
  spf: true
hosts:
- cert_expires: Feb  6 21:51:21 2027 GMT
  host: toolpin.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Toolpin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toolpin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Toolpin
provider_slug: toolpin-dev
slug: toolpin-dev-domain-security
source_filename: toolpin-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toolpin.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 21:51:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: toolpin.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toolpin-dev/security/toolpin-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Monitoring
- MCP
- Uptime
- Integrity
- Open Source
---
