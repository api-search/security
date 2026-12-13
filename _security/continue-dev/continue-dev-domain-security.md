---
api_specs:
- filename: continue-dev-ide-api-openapi.yml
  format: yaml
  label: Continue Ide API
  slug: continue-dev-ide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/continue-dev/openapi/continue-dev-ide-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: continue.dev
  spf: true
hosts:
- cert_expires: Feb 16 20:32:49 2027 GMT
  host: www.continue.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 16 10:22:48 2027 GMT
  host: docs.continue.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 16 20:32:49 2027 GMT
  host: continue.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Continue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Continue, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Continue
provider_slug: continue-dev
slug: continue-dev-domain-security
source_filename: continue-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.continue.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 20:32:49 2027 GMT\n  hsts: false\n- host: docs.continue.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:22:48 2027 GMT\n  hsts: false\n- host: continue.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 20:32:49 2027 GMT\n  hsts: false\ndomains:\n- domain: continue.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/continue-dev/security/continue-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Developer Tools
- Code Assistant
- Open Source
- VS Code
- JetBrains
- CLI
- MCP
- Apache 2.0
---
