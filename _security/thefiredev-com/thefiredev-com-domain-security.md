---
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thefiredev.com
  spf: true
hosts:
- cert_expires: Feb 19 21:49:10 2027 GMT
  host: thefiredev.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: thefiredev-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for thefiredev-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: thefiredev-com
provider_slug: thefiredev-com
slug: thefiredev-com-domain-security
source_filename: thefiredev-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thefiredev.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 21:49:10 2027 GMT\n  hsts: null\ndomains:\n- domain: thefiredev.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thefiredev-com/security/thefiredev-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
