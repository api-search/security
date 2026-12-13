---
api_specs:
- filename: wahlu-com-openapi-generated.yml
  format: yaml
  label: Wahlu API
  slug: wahlu-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahlu-com/openapi/_ae-authored/wahlu-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wahlu.com
  spf: true
hosts:
- cert_expires: Jan 25 07:05:01 2027 GMT
  host: wahlu.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wahlu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wahlu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wahlu
provider_slug: wahlu-com
slug: wahlu-com-domain-security
source_filename: wahlu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wahlu.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:05:01 2027 GMT\n  hsts: false\ndomains:\n- domain: wahlu.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wahlu-com/security/wahlu-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Scheduling
- Automation
- AI Agents
- Link-in-bio
---
