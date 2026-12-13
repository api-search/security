---
api_specs:
- filename: salestouch-io-openapi-generated.yml
  format: yaml
  label: SalesTouch API
  slug: salestouch-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salestouch-io/openapi/_ae-authored/salestouch-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: salestouch.io
  spf: true
hosts:
- cert_expires: Dec 26 01:10:25 2026 GMT
  host: salestouch.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SalesTouch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SalesTouch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SalesTouch
provider_slug: salestouch-io
slug: salestouch-io-domain-security
source_filename: salestouch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: salestouch.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 01:10:25 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: salestouch.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salestouch-io/security/salestouch-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- LinkedIn
- MCP
- Automation
---
