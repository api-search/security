---
api_specs:
- filename: ganttfather-com-openapi-generated.yml
  format: yaml
  label: GanttFather API
  slug: ganttfather-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ganttfather-com/openapi/_ae-authored/ganttfather-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: ganttfather.com
  spf: true
hosts:
- cert_expires: Jan 11 16:09:27 2027 GMT
  host: ganttfather.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GanttFather Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GanttFather, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GanttFather
provider_slug: ganttfather-com
slug: ganttfather-com-domain-security
source_filename: ganttfather-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ganttfather.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 16:09:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ganttfather.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/ganttfather-com/security/ganttfather-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gantt Chart
- Project Management
- Collaboration
- Templates
- AI Assistant
- Free Software
---
