---
api_specs:
- filename: stewai-com-openapi-generated.yml
  format: yaml
  label: StewAI API
  slug: stewai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stewai-com/openapi/_ae-authored/stewai-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: stewai.com
  spf: true
hosts:
- cert_expires: Dec 31 12:48:18 2026 GMT
  host: stewai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StewAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StewAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: StewAI
provider_slug: stewai-com
slug: stewai-com-domain-security
source_filename: stewai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stewai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 12:48:18 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stewai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stewai-com/security/stewai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Automation
- Workflows
- Marketplace
- Visual
---
