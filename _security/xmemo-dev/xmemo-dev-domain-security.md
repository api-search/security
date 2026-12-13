---
api_specs:
- filename: xmemo-dev-openapi-generated.yml
  format: yaml
  label: XMemo API
  slug: xmemo-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmemo-dev/openapi/_ae-authored/xmemo-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: xmemo.dev
  spf: true
hosts:
- cert_expires: Jan 19 19:55:37 2027 GMT
  host: xmemo.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: XMemo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XMemo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: XMemo
provider_slug: xmemo-dev
slug: xmemo-dev-domain-security
source_filename: xmemo-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xmemo.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:55:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xmemo.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xmemo-dev/security/xmemo-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Memory
- Artificial Intelligence
- Agents
- MCP
---
