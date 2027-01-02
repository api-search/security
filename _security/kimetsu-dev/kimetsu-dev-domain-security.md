---
api_specs:
- filename: kimetsu-dev-a2a-api-openapi.yml
  format: yaml
  label: Kimetsu A2A API
  slug: kimetsu-dev-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kimetsu-dev/openapi/kimetsu-dev-a2a-api-openapi.yml
- filename: kimetsu-dev-discovery-api-openapi.yml
  format: yaml
  label: Kimetsu Discovery API
  slug: kimetsu-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kimetsu-dev/openapi/kimetsu-dev-discovery-api-openapi.yml
- filename: kimetsu-dev-sidequest-api-openapi.yml
  format: yaml
  label: Kimetsu Sidequest API
  slug: kimetsu-dev-sidequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kimetsu-dev/openapi/kimetsu-dev-sidequest-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kimetsu.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - openai
hosts:
- cert_expires: Jan 19 05:04:23 2027 GMT
  host: kimetsu.dev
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
- cert_expires: Jan 19 04:02:49 2027 GMT
  host: agents.kimetsu.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kimetsu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kimetsu, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Kimetsu
provider_slug: kimetsu-dev
slug: kimetsu-dev-domain-security
source_filename: kimetsu-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kimetsu.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 05:04:23 2027 GMT\n  hsts: false\n- host: agents.kimetsu.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 04:02:49 2027 GMT\n  hsts: false\ndomains:\n- domain: kimetsu.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kimetsu-dev/security/kimetsu-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- AI Agents
- Agent Memory
- Coding Agents
- MCP
- A2A
- Developer Tools
- Open Source
- Rust
- Agent Discovery
- Public Goods
---
