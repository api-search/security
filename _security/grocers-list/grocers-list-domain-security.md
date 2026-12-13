---
api_specs:
- filename: grocers-list-openapi-generated.yml
  format: yaml
  label: GRO API
  slug: grocers-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grocers-list/openapi/_ae-authored/grocers-list-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: gro.co
  spf: true
hosts:
- cert_expires: Jan 23 15:50:46 2027 GMT
  host: developers.gro.co
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 15:50:46 2027 GMT
  host: lets.gro.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GRO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GRO, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GRO
provider_slug: grocers-list
slug: grocers-list-domain-security
source_filename: grocers-list-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developers.gro.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:50:46 2027 GMT\n  hsts: false\n- host: lets.gro.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 15:50:46 2027 GMT\n  hsts: false\ndomains:\n- domain: gro.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grocers-list/security/grocers-list-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Marketing
- Automation
- Instagram
- Email
---
