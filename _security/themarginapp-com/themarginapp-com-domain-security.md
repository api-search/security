---
api_specs:
- filename: themarginapp-com-openapi-generated.yml
  format: yaml
  label: The Margin API
  slug: themarginapp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themarginapp-com/openapi/_ae-authored/themarginapp-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-26'
    index:
    - alpn:
      - h2
      target: themarginapp.com
    published: true
  dnssec: true
  domain: themarginapp.com
  spf: true
hosts:
- cert_expires: Feb 17 03:58:01 2027 GMT
  host: themarginapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Margin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Margin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: The Margin
provider_slug: themarginapp-com
slug: themarginapp-com-domain-security
source_filename: themarginapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: themarginapp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 03:58:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: themarginapp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: true\n    index:\n    - target: themarginapp.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/themarginapp-com/security/themarginapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Family Organizer
- Planner
- AI Assistant
- Chores
- Family Chat
---
