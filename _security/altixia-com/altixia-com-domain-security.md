---
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "google.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-21'
    index:
    - alpn:
      - h2
      target: altixia.com
    published: true
  dnssec: true
  domain: altixia.com
  spf: true
hosts:
- cert_expires: Jan 18 03:09:41 2027 GMT
  host: books.altixia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Altixia LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Altixia LLC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Altixia LLC
provider_slug: altixia-com
slug: altixia-com-domain-security
source_filename: altixia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: books.altixia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 03:09:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: altixia.com\n  dnssec: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"google.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: true\n    index:\n    - target: altixia.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/altixia-com/security/altixia-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Bookkeeping
- Artificial Intelligence
- Financial Services
- Software-as-a-Service
- Multilingual
---
