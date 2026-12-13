---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: sandboxapi.dev
  spf: true
hosts:
- cert_expires: Dec 28 08:51:31 2026 GMT
  host: sandboxapi.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SandboxAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SandboxAPI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SandboxAPI
provider_slug: sandboxapi-dev
slug: sandboxapi-dev-domain-security
source_filename: sandboxapi-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sandboxapi.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 08:51:31 2026 GMT\n  hsts: false\ndomains:\n- domain: sandboxapi.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sandboxapi-dev/security/sandboxapi-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Code Execution
- Sandbox
- Developer Tools
- Platform
---
