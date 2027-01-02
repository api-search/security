---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: grandir.com
  spf: true
hosts:
- cert_expires: Jan 25 12:23:03 2027 GMT
  host: grandir.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Grandir Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Grandir, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Grandir
provider_slug: grandir
slug: grandir-domain-security
source_filename: grandir-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grandir.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 25 12:23:03 2027 GMT\n  hsts: false\ndomains:\n- domain: grandir.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grandir/security/grandir-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Education
- Early Childhood
- France
- FamilyFirst
- Non-Profit
- Company
---
