---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: forgeglobal.com
  spf: true
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: jettoken.net
  spf: false
hosts:
- cert_expires: Feb 16 05:16:56 2027 GMT
  host: forgeglobal.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 20 17:50:53 2027 GMT
  host: www.jettoken.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Jet Token Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jet Token, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Jet Token
provider_slug: jet-token
slug: jet-token-domain-security
source_filename: jet-token-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forgeglobal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:16:56 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.jettoken.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 17:50:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: forgeglobal.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n- domain: jettoken.net\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jet-token/security/jet-token-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
