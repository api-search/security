---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: magicshields.co.jp
  spf: true
hosts:
- cert_expires: Mar 10 21:16:48 2027 GMT
  host: magicshields.co.jp
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Magicshields Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Magicshields, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Magicshields
provider_slug: magicshields
slug: magicshields-domain-security
source_filename: magicshields-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: magicshields.co.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 21:16:48 2027 GMT\n  hsts: false\ndomains:\n- domain: magicshields.co.jp\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magicshields/security/magicshields-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
