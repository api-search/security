---
api_specs:
- filename: micronotes-openapi.json
  format: json
  label: Micronotes API
  slug: micronotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronotes/openapi/micronotes-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: eligen.io
  spf: true
hosts:
- cert_expires: Feb 15 22:55:21 2027 GMT
  host: eligen.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Micronotes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Micronotes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Micronotes
provider_slug: micronotes
slug: micronotes-domain-security
source_filename: micronotes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eligen.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 22:55:21 2027 GMT\n  hsts: false\ndomains:\n- domain: eligen.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/micronotes/security/micronotes-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketing
- Fintech
- Personalization
- Analytics
- Credit Union
---
