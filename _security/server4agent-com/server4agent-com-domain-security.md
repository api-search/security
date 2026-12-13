---
api_specs:
- filename: server4agent-com-openapi-generated.yml
  format: yaml
  label: Server4Agent API
  slug: server4agent-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server4agent-com/openapi/_ae-authored/server4agent-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: server4agent.com
  spf: true
hosts:
- cert_expires: Jan 28 05:27:24 2027 GMT
  host: server4agent.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Server4Agent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Server4Agent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Server4Agent
provider_slug: server4agent-com
slug: server4agent-com-domain-security
source_filename: server4agent-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: server4agent.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:27:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: server4agent.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/server4agent-com/security/server4agent-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Platform
- No-Code
- Deployment
---
