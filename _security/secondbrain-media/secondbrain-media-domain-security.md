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
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: secondbrain.media
  spf: true
hosts:
- cert_expires: Feb 21 23:59:37 2027 GMT
  host: secondbrain.media
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Secondbrain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Secondbrain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Secondbrain
provider_slug: secondbrain-media
slug: secondbrain-media-domain-security
source_filename: secondbrain-media-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: secondbrain.media\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: secondbrain.media\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secondbrain-media/security/secondbrain-media-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Work continuity
- Meeting recaps
- Knowledge Graph
- Integration
---
