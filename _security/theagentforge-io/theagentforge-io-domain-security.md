---
api_specs:
- filename: theagentforge-io-api-openapi.json
  format: json
  label: The Agent Forge public API API
  slug: the-agent-forge-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theagentforge-io/openapi/_original/theagentforge-io-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: theagentforge.io
  spf: true
hosts:
- cert_expires: Jan 12 12:00:24 2027 GMT
  host: theagentforge.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Agent Forge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Agent Forge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Agent Forge
provider_slug: theagentforge-io
slug: theagentforge-io-domain-security
source_filename: theagentforge-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theagentforge.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 12:00:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: theagentforge.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theagentforge-io/security/theagentforge-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Benchmarking
- Transparency
- Open Source
- Referee
---
