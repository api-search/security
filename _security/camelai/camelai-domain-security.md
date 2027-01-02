---
api_specs:
- filename: camelai-openapi-generated.yml
  format: yaml
  label: camelAI API
  slug: camelai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/camelai/openapi/_ae-authored/camelai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: camelai.com
  spf: true
hosts:
- cert_expires: Feb  9 20:35:32 2027 GMT
  host: camelai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: camelAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for camelAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: camelAI
provider_slug: camelai
slug: camelai-domain-security
source_filename: camelai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: camelai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 20:35:32 2027 GMT\n  hsts: false\ndomains:\n- domain: camelai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/camelai/security/camelai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Open Source
- Agent Hosting
- Cloud
- Developer Tools
---
