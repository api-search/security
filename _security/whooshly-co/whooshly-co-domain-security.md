---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: whooshly.co
  spf: true
hosts:
- cert_expires: Feb 22 17:29:02 2027 GMT
  host: whooshly.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Whooshly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whooshly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Whooshly
provider_slug: whooshly-co
slug: whooshly-co-domain-security
source_filename: whooshly-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whooshly.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 17:29:02 2027 GMT\n  hsts: false\ndomains:\n- domain: whooshly.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whooshly-co/security/whooshly-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Marketing
- Link Shortener
- QR Codes
- UTMBuilder
---
