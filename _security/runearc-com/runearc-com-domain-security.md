---
api_specs:
- filename: runearc-com-openapi.yml
  format: yaml
  label: Runearc REST API
  slug: runearc-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runearc-com/openapi/runearc-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: true
  domain: runearc.com
  spf: true
hosts:
- cert_expires: Feb  6 16:22:57 2027 GMT
  host: runearc.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Runearc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Runearc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Runearc
provider_slug: runearc-com
slug: runearc-com-domain-security
source_filename: runearc-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runearc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 16:22:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: runearc.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runearc-com/security/runearc-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- Email API
- Transactional Email
- Inboxes
- Webhook
- MCP
- AI Agents
- Custom Domains
---
