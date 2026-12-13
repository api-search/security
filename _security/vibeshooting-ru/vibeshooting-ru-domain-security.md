---
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vibeshooting.ru
  spf: false
hosts:
- cert_expires: Jan  9 16:34:47 2027 GMT
  host: vibeshooting.ru
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: vibeshooting Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vibeshooting, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: vibeshooting
provider_slug: vibeshooting-ru
slug: vibeshooting-ru-domain-security
source_filename: vibeshooting-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vibeshooting.ru\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 16:34:47 2027 GMT\n  hsts: false\ndomains:\n- domain: vibeshooting.ru\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vibeshooting-ru/security/vibeshooting-ru-domain-security.yml
summary_line: TLSv1.3
tags:
- Photography
- Artificial Intelligence
- Production
- Russia
- Commercial
---
