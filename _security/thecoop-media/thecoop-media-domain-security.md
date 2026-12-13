---
api_specs:
- filename: thecoop-media-data-openapi.yml
  format: yaml
  label: THE COOP data API
  slug: data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecoop-media/openapi/thecoop-media-data-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: thecoop.media
  spf: true
hosts:
- cert_expires: Dec 27 11:58:56 2026 GMT
  host: thecoop.media
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: THE COOP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for THE COOP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: THE COOP
provider_slug: thecoop-media
slug: thecoop-media-domain-security
source_filename: thecoop-media-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thecoop.media\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 11:58:56 2026 GMT\n  hsts: false\ndomains:\n- domain: thecoop.media\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thecoop-media/security/thecoop-media-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Journalism
- iGaming
- Publishing
- Research
- Technology
- MCP
---
