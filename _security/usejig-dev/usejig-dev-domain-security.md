---
api_specs:
- filename: usejig-dev-openapi-generated.yml
  format: yaml
  label: Troth API
  slug: usejig-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usejig-dev/openapi/_ae-authored/usejig-dev-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: troth.dev
  spf: false
hosts:
- cert_expires: Feb 23 12:44:24 2027 GMT
  host: troth.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Troth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Troth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Troth
provider_slug: usejig-dev
slug: usejig-dev-domain-security
source_filename: usejig-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: troth.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 12:44:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: troth.dev\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usejig-dev/security/usejig-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
