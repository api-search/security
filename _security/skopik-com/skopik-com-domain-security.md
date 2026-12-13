---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: skopik.com
  spf: false
hosts:
- cert_expires: Feb 20 22:03:21 2027 GMT
  host: skopik.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: skopik-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for skopik-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: skopik-com
provider_slug: skopik-com
slug: skopik-com-domain-security
source_filename: skopik-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skopik.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 22:03:21 2027 GMT\n  hsts: false\ndomains:\n- domain: skopik.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skopik-com/security/skopik-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
