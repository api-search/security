---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: madwire.com
  spf: true
hosts:
- cert_expires: Jan 23 05:19:35 2027 GMT
  host: www.madwire.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Madwire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Madwire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Madwire
provider_slug: madwiremedia
slug: madwiremedia-domain-security
source_filename: madwiremedia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.madwire.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 23 05:19:35 2027 GMT\n  hsts: false\ndomains:\n- domain: madwire.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/madwiremedia/security/madwiremedia-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Marketing
- Small Business
- Software
- Colorado
---
