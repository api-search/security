---
api_specs:
- filename: axiomai-openapi-generated.yml
  format: yaml
  label: Axiom.ai API
  slug: axiomai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axiomai/openapi/_ae-authored/axiomai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: axiom.ai
  spf: true
hosts:
- cert_expires: Mar  3 15:41:46 2027 GMT
  host: axiom.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Axiom.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Axiom.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Axiom.ai
provider_slug: axiomai
slug: axiomai-domain-security
source_filename: axiomai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: axiom.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 15:41:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: axiom.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/axiomai/security/axiomai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automation
- No-Code
- Web Scraping
- Artificial Intelligence
---
