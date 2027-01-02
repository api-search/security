---
api_specs:
- filename: hsdmj-com-agent-connect-api-openapi.yml
  format: yaml
  label: Siddiqiya Technology Agent connect API
  slug: hsdmj-com-agent-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsdmj-com/openapi/hsdmj-com-agent-connect-api-openapi.yml
- filename: hsdmj-com-eftnix-agent-hire-api-openapi.yml
  format: yaml
  label: Siddiqiya Technology Eftnix Agent Hire API
  slug: hsdmj-com-eftnix-agent-hire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsdmj-com/openapi/hsdmj-com-eftnix-agent-hire-api-openapi.yml
- filename: hsdmj-com-system-api-openapi.yml
  format: yaml
  label: Siddiqiya Technology System API
  slug: hsdmj-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsdmj-com/openapi/hsdmj-com-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hsdmj.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 17:22:21 2027 GMT
  host: hsdmj.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Siddiqiya Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Siddiqiya Technology, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Siddiqiya Technology
provider_slug: hsdmj-com
slug: hsdmj-com-domain-security
source_filename: hsdmj-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hsdmj.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 17:22:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hsdmj.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hsdmj-com/security/hsdmj-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- A2A
- MCP
- Content Generation
- Translation
- Point-of-Sale
- Bangladesh
---
