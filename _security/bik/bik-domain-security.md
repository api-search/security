---
api_specs:
- filename: bik-openapi-generated.yml
  format: yaml
  label: BIK API
  slug: bik-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bik/openapi/_ae-authored/bik-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: bik.ai
  spf: true
hosts:
- cert_expires: Mar  4 20:31:39 2027 GMT
  host: bik.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BIK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BIK, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BIK
provider_slug: bik
slug: bik-domain-security
source_filename: bik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bik.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 20:31:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: bik.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bik/security/bik-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Commerce
- CRM
- AI Agents
- E-Commerce
---
