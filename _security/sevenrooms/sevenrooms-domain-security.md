---
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: sevenrooms.com
  spf: true
hosts:
- cert_expires: Feb  7 17:59:36 2027 GMT
  host: sevenrooms.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 22 22:19:55 2027 GMT
  host: api-docs.sevenrooms.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SevenRooms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SevenRooms, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SevenRooms
provider_slug: sevenrooms
slug: sevenrooms-domain-security
source_filename: sevenrooms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sevenrooms.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:59:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-docs.sevenrooms.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 22:19:55 2027 GMT\n  hsts: false\ndomains:\n- domain: sevenrooms.com\n  dnssec: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sevenrooms/security/sevenrooms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Restaurant
- Reservations
- Waitlist
- CRM
- Marketing
- Hospitality
- Guest Experience
---
