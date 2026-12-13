---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pokes.dev
  spf: true
hosts:
- cert_expires: Feb 11 11:19:26 2027 GMT
  host: pokes.dev
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pokes-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pokes-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: pokes-dev
provider_slug: pokes-dev
slug: pokes-dev-domain-security
source_filename: pokes-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pokes.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:19:26 2027 GMT\n  hsts: null\ndomains:\n- domain: pokes.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pokes-dev/security/pokes-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
