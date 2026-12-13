---
api_specs:
- filename: agent-37-openapi-generated.yml
  format: yaml
  label: Agent 37 API
  slug: agent-37-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-37/openapi/_ae-authored/agent-37-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: agent37.com
  spf: true
hosts:
- cert_expires: Jan  2 23:04:15 2027 GMT
  host: www.agent37.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agent 37 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent 37, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Agent 37
provider_slug: agent-37
slug: agent-37-domain-security
source_filename: agent-37-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.agent37.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 23:04:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agent37.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agent-37/security/agent-37-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Sandbox
- Cloud
- Platform
- Automation
- Company
---
