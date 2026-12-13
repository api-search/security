---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: equityzen.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: growfix.org
  spf: true
hosts:
- cert_expires: Jun 13 23:59:59 2027 GMT
  host: equityzen.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 14 10:41:59 2027 GMT
  host: www.growfix.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: api.growfix.org
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Growfix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Growfix, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Growfix
provider_slug: growfix
slug: growfix-domain-security
source_filename: growfix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equityzen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:59:59 2027 GMT\n  hsts: null\n- host: www.growfix.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 10:41:59 2027 GMT\n  hsts: false\n- host: api.growfix.org\n  https: false\ndomains:\n- domain: equityzen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n- domain: growfix.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/growfix/security/growfix-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
