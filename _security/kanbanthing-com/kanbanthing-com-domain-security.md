---
api_specs:
- filename: kanbanthing-com-openapi-generated.yml
  format: yaml
  label: KanbanThing API
  slug: kanbanthing-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanbanthing-com/openapi/_ae-authored/kanbanthing-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: false
  dnssec: false
  domain: kanbanthing.com
  spf: false
hosts:
- cert_expires: Dec 16 15:11:07 2026 GMT
  host: kanbanthing.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KanbanThing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KanbanThing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: KanbanThing
provider_slug: kanbanthing-com
slug: kanbanthing-com-domain-security
source_filename: kanbanthing-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kanbanthing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 16 15:11:07 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kanbanthing.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: false\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/kanbanthing-com/security/kanbanthing-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Kanban
- Productivity
- Collaboration
- No Sign Up
- AI Integration
---
