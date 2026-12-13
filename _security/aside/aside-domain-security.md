---
api_specs:
- filename: aside-download-api-openapi.yml
  format: yaml
  label: Aside Download API
  slug: aside-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aside/openapi/aside-download-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: aside.com
  spf: true
hosts:
- cert_expires: Feb 23 22:09:03 2027 GMT
  host: aside.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aside Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aside, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Aside
provider_slug: aside
slug: aside-domain-security
source_filename: aside-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aside.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:09:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: aside.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aside/security/aside-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Browser
- Browser Agent
- Automation
- MCP
- CLI
- Password Manager
- AI Agents
- Browser Automation
- Developer Tools
- Y Combinator
---
