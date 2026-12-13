---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: equityzen.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: indigofair.org
  spf: true
hosts:
- cert_expires: Jun 13 23:59:59 2027 GMT
  host: equityzen.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  5 21:30:48 2027 GMT
  host: www.indigofair.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Indigofair Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Indigofair, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Indigofair
provider_slug: indigofair
slug: indigofair-domain-security
source_filename: indigofair-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equityzen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:59:59 2027 GMT\n  hsts: null\n- host: www.indigofair.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 21:30:48 2027 GMT\n  hsts: false\ndomains:\n- domain: equityzen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n- domain: indigofair.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indigofair/security/indigofair-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
