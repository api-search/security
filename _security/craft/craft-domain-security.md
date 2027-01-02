---
api_specs:
- filename: craft-openapi-generated.yml
  format: yaml
  label: Craft API
  slug: craft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craft/openapi/_ae-authored/craft-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: craft.do
  spf: true
hosts:
- cert_expires: Mar  3 12:51:57 2027 GMT
  host: www.craft.do
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 06:40:36 2027 GMT
  host: connect.craft.do
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Craft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Craft, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Craft
provider_slug: craft
slug: craft-domain-security
source_filename: craft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.craft.do\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:51:57 2027 GMT\n  hsts: false\n- host: connect.craft.do\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:40:36 2027 GMT\n  hsts: null\ndomains:\n- domain: craft.do\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/craft/security/craft-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Consumer
- Productivity
- Notes
- Documents
- Note Taking
- Task
- Collaboration
- Writing
- Artificial Intelligence
- MCP
- Extensions
---
