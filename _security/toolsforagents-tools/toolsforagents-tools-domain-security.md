---
api_specs:
- filename: toolsforagents-tools-openapi-generated.yml
  format: yaml
  label: Tools for Agents API
  slug: toolsforagents-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsforagents-tools/openapi/_ae-authored/toolsforagents-tools-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: toolsforagents.tools
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 14:01:53 2027 GMT
  host: toolsforagents.tools
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 14:01:53 2027 GMT
  host: api.toolsforagents.tools
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tools for Agents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tools for Agents, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tools for Agents
provider_slug: toolsforagents-tools
slug: toolsforagents-tools-domain-security
source_filename: toolsforagents-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toolsforagents.tools\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:01:53 2027 GMT\n  hsts: false\n- host: api.toolsforagents.tools\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:01:53 2027 GMT\n  hsts: null\ndomains:\n- domain: toolsforagents.tools\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toolsforagents-tools/security/toolsforagents-tools-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Automation
- Orchestration
- Agents
- Tools
---
