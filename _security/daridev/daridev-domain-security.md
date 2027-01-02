---
api_specs:
- filename: daridev-openapi-generated.yml
  format: yaml
  label: Dari Router and Link API
  slug: daridev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daridev/openapi/_ae-authored/daridev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: dari.dev
  spf: true
hosts:
- cert_expires: Feb 21 16:51:30 2027 GMT
  host: dari.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dari Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dari, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dari
provider_slug: daridev
slug: daridev-domain-security
source_filename: daridev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dari.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:51:30 2027 GMT\n  hsts: false\ndomains:\n- domain: dari.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/daridev/security/daridev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- LLM Routing
- Model Router
- Coding Agents
- AI Gateway
- Developer Tools
- OpenAI-Compatible
---
