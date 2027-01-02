---
api_specs:
- filename: tooljet-applications-api-openapi.yml
  format: yaml
  label: ToolJet Applications API
  slug: tooljet-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooljet/openapi/tooljet-applications-api-openapi.yml
- filename: tooljet-groups-api-openapi.yml
  format: yaml
  label: ToolJet Groups API
  slug: tooljet-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooljet/openapi/tooljet-groups-api-openapi.yml
- filename: tooljet-users-api-openapi.yml
  format: yaml
  label: ToolJet Users API
  slug: tooljet-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooljet/openapi/tooljet-users-api-openapi.yml
- filename: tooljet-workspaces-api-openapi.yml
  format: yaml
  label: ToolJet Workspaces API
  slug: tooljet-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tooljet/openapi/tooljet-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tooljet.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: your-tooljet-instance.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 23:48:17 2027 GMT
  host: tooljet.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 22:03:44 2027 GMT
  host: docs.tooljet.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: your-tooljet-instance.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ToolJet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToolJet, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ToolJet
provider_slug: tooljet
slug: tooljet-domain-security
source_filename: tooljet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tooljet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:48:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tooljet.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 22:03:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: your-tooljet-instance.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tooljet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: your-tooljet-instance.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tooljet/security/tooljet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Low-Code
- Internal Tools
- Open Source
- Application Builder
- Workflow Automation
- No-Code
- Dashboards
- AI Agents
---
