---
api_specs:
- filename: i-kanban-com-core-openapi-generated.yml
  format: yaml
  label: iKanban core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/i-kanban-com/openapi/_ae-authored/i-kanban-com-core-openapi-generated.yml
- filename: i-kanban-com-react-rust-fullstack-openapi-generated.yml
  format: yaml
  label: iKanban react rust fullstack API
  slug: react-rust-fullstack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/i-kanban-com/openapi/_ae-authored/i-kanban-com-react-rust-fullstack-openapi-generated.yml
- filename: i-kanban-com-settings-openapi-generated.yml
  format: yaml
  label: iKanban settings API
  slug: settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/i-kanban-com/openapi/_ae-authored/i-kanban-com-settings-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: i-kanban.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: i-kanban.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: mcp.i-kanban.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: docs.i-kanban.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: iKanban Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iKanban, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: iKanban
provider_slug: i-kanban-com
slug: i-kanban-com-domain-security
source_filename: i-kanban-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: i-kanban.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: false\n- host: mcp.i-kanban.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\n- host: docs.i-kanban.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: i-kanban.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/i-kanban-com/security/i-kanban-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Project Management
- Task Automation
- Software Development
- Collaboration
---
