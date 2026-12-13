---
api_specs:
- filename: remnus-com-openapi-generated.yml
  format: yaml
  label: Remnus API
  slug: remnus-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnus-com/openapi/_ae-authored/remnus-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: remnus.com
  spf: false
hosts:
- cert_expires: Dec 21 12:29:22 2026 GMT
  host: remnus.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Remnus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Remnus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Remnus
provider_slug: remnus-com
slug: remnus-com-domain-security
source_filename: remnus-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: remnus.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 21 12:29:22 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: remnus.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/remnus-com/security/remnus-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Collaboration
- Project Management
- Open Source
---
