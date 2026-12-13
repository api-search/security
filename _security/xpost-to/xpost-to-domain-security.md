---
api_specs:
- filename: xpost-to-openapi-generated.yml
  format: yaml
  label: xpost API
  slug: xpost-to-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpost-to/openapi/_ae-authored/xpost-to-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: xpost.to
  spf: true
hosts:
- cert_expires: Jan  8 17:49:42 2027 GMT
  host: xpost.to
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: xpost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xpost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: xpost
provider_slug: xpost-to
slug: xpost-to-domain-security
source_filename: xpost-to-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xpost.to\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 17:49:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: xpost.to\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xpost-to/security/xpost-to-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Automation
- AI Agents
- Marketing
- Software-as-a-Service
---
