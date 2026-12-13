---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: grintahub.com
  spf: true
hosts:
- cert_expires: Feb 23 17:32:00 2027 GMT
  host: grintahub.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GrintaHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GrintaHub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GrintaHub
provider_slug: grintahub
slug: grintahub-domain-security
source_filename: grintahub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grintahub.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 23 17:32:00 2027 GMT\n  hsts: false\ndomains:\n- domain: grintahub.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grintahub/security/grintahub-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
---
