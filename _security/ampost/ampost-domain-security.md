---
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: ampost.io
  spf: true
hosts:
- cert_expires: Feb  4 17:06:16 2027 GMT
  host: ampost.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Nov 30 15:43:43 2026 GMT
  host: api.ampost.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ampost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ampost, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ampost
provider_slug: ampost
slug: ampost-domain-security
source_filename: ampost-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ampost.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:06:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ampost.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Nov 30 15:43:43 2026 GMT\n  hsts: null\ndomains:\n- domain: ampost.io\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ampost/security/ampost-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media API
- Unified Publishing
- Developers
- AI Agents
- Software-as-a-Service
- Agencies
- OAuth
- Scheduling
---
