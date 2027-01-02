---
api_specs:
- filename: releasepad-io-openapi-generated.yml
  format: yaml
  label: ReleasePad Management API
  slug: releasepad-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releasepad-io/openapi/_ae-authored/releasepad-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: releasepad.io
  spf: true
hosts:
- cert_expires: Feb 10 01:34:11 2027 GMT
  host: www.releasepad.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ReleasePad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReleasePad, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ReleasePad
provider_slug: releasepad-io
slug: releasepad-io-domain-security
source_filename: releasepad-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.releasepad.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 01:34:11 2027 GMT\n  hsts: false\ndomains:\n- domain: releasepad.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/releasepad-io/security/releasepad-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Changelog
- Release Notes
- Product Updates
- Developer Tools
- Software-as-a-Service
- MCP
- Webhook
---
