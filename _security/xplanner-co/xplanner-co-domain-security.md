---
api_specs:
- filename: xplanner-co-openapi-generated.yml
  format: yaml
  label: XPlanner API
  slug: xplanner-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xplanner-co/openapi/_ae-authored/xplanner-co-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: xplanner.co
  spf: false
hosts:
- cert_expires: Feb  7 23:03:05 2027 GMT
  host: xplanner.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: XPlanner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XPlanner, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: XPlanner
provider_slug: xplanner-co
slug: xplanner-co-domain-security
source_filename: xplanner-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xplanner.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:03:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xplanner.co\n  dnssec: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xplanner-co/security/xplanner-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Social Media
- Content Planning
- Automation
- Collaboration
---
