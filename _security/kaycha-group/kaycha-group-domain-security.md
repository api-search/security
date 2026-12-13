---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: forgeglobal.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: kaychagroup.com
  spf: false
hosts:
- cert_expires: Feb 16 05:16:56 2027 GMT
  host: forgeglobal.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  8 17:34:19 2027 GMT
  host: www.kaychagroup.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kaycha Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaycha Group, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kaycha Group
provider_slug: kaycha-group
slug: kaycha-group-domain-security
source_filename: kaycha-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forgeglobal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:16:56 2027 GMT\n  hsts: null\n- host: www.kaychagroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 17:34:19 2027 GMT\n  hsts: false\ndomains:\n- domain: forgeglobal.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n- domain: kaychagroup.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaycha-group/security/kaycha-group-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
