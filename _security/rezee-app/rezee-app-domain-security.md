---
api_specs:
- filename: rezee-app-openapi-generated.yml
  format: yaml
  label: Rezee API
  slug: rezee-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezee-app/openapi/_ae-authored/rezee-app-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rezee.app
  spf: true
hosts:
- cert_expires: Feb 19 22:14:59 2027 GMT
  host: rezee.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rezee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rezee, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Rezee
provider_slug: rezee-app
slug: rezee-app-domain-security
source_filename: rezee-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rezee.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 22:14:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rezee.app\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rezee-app/security/rezee-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Collaboration
- Project Management
- Software-as-a-Service
- Productivity
---
